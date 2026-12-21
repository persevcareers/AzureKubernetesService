# Complete AGIC Deployment on Existing AKS with Automatic Azure Application Gateway (L7 LB) Provisioning

## 1. Deployment Overview

### Target Infrastructure

| Component | Value |
|---|---|
| AKS Cluster | `dev-k8s-cluster` |
| Resource Group | `dev-env` |
| AKS Node Resource Group | Auto-discovered (`MC_dev-env_dev-k8s-cluster_southindia`) |
| Azure Region | South India |
| Ingress Controller | AGIC (AKS Managed Add-on) |
| L7 Load Balancer | Azure Application Gateway (Automatically Provisioned) |
| Application Gateway SKU | `Standard_v2` |
| Deployment Method | Azure CLI + `kubectl` |
| NGINX Ingress Controller | Not required |
| Helm | Not required |

### Architecture

```text
                       INTERNET
                           |
                       PUBLIC IP
                           |
              AZURE APPLICATION GATEWAY
                      STANDARD_V2
                       (LAYER 7)
                           |
                          AGIC
                   (MANAGED ADD-ON)
                           |
                     EXISTING AKS
                   dev-k8s-cluster
                           |
                 KUBERNETES INGRESS
                           |
                    CLUSTERIP SERVICE
                           |
                         PODS
```

---

## 2. Prerequisites & Networking Requirements

Required:
* Existing AKS cluster (`dev-k8s-cluster` in `dev-env`).
* Azure CLI (`az`) and `kubectl` installed locally.
* Permissions to enable AKS add-ons, create subnets/resources, and assign roles.

Networking Rules:
* Application Gateway requires a **dedicated subnet** inside the existing AKS VNet.
* The subnet CIDR must belong to the VNet address space and **must not overlap** with any existing subnet.
* Microsoft generally recommends a **`/24` subnet** (251 usable IPs) for Application Gateway v2 to accommodate autoscaling.
* **Do not pre-create the subnet** when using `--appgw-subnet-cidr`; Azure creates it automatically.

---

## 3. Login to Azure

```bash
az login

# List and select subscription
az account list --output table
az account set --subscription "<SUBSCRIPTION-ID>"

# Verify active subscription
az account show --output table
```

---

## 4. Set Environment Variables

```bash
RESOURCE_GROUP="dev-env"
AKS_NAME="dev-k8s-cluster"
APPGW_NAME="dev-k8s-appgw"

# Verify cluster access
az aks show \
  --resource-group "$RESOURCE_GROUP" \
  --name "$AKS_NAME" \
  --output table
```

---

## 5. Identify AKS Node Resource Group

The automatically provisioned Application Gateway will be placed inside the AKS-managed node resource group.

```bash
NODE_RG=$(az aks show \
  --resource-group "$RESOURCE_GROUP" \
  --name "$AKS_NAME" \
  --query nodeResourceGroup \
  --output tsv)

echo "AKS Resource Group:      $RESOURCE_GROUP"
echo "AKS Node Resource Group: $NODE_RG"
```

---

## 6. Inspect AKS Networking Configuration

```bash
echo "Network Plugin:"
az aks show --resource-group "$RESOURCE_GROUP" --name "$AKS_NAME" --query networkProfile.networkPlugin --output tsv

echo "Network Mode:"
az aks show --resource-group "$RESOURCE_GROUP" --name "$AKS_NAME" --query networkProfile.networkMode --output tsv

echo "Network Policy:"
az aks show --resource-group "$RESOURCE_GROUP" --name "$AKS_NAME" --query networkProfile.networkPolicy --output tsv

echo "Node Pools:"
az aks show \
  --resource-group "$RESOURCE_GROUP" \
  --name "$AKS_NAME" \
  --query "agentPoolProfiles[].{name:name,mode:mode,count:count,vnetSubnetId:vnetSubnetId}" \
  --output table
```

---

## 7. Discover AKS VNet and Node Subnet

```bash
# Step 1: Try reading subnet ID from AKS node pool config
AKS_SUBNET_ID=$(az aks show \
  --resource-group "$RESOURCE_GROUP" \
  --name "$AKS_NAME" \
  --query "agentPoolProfiles[0].vnetSubnetId" \
  --output tsv)

# Step 2: Fallback to VMSS NICs if vnetSubnetId is empty
if [ -z "$AKS_SUBNET_ID" ]; then
  AKS_SUBNET_ID=$(az vmss list \
    --resource-group "$NODE_RG" \
    --query "[0].virtualMachineProfile.networkProfile.networkInterfaceConfigurations[0].ipConfigurations[0].subnet.id" \
    --output tsv)
fi

# Step 3: Fallback to standard NICs if VMSS returned empty
if [ -z "$AKS_SUBNET_ID" ]; then
  AKS_SUBNET_ID=$(az network nic list \
    --resource-group "$NODE_RG" \
    --query "[0].ipConfigurations[0].subnet.id" \
    --output tsv)
fi

# Validate discovery
if [ -z "$AKS_SUBNET_ID" ]; then
  echo "ERROR: Could not discover AKS subnet ID. Inspect VMSS/NICs manually."
  exit 1
fi

# Extract VNet name and resource group
VNET_NAME=$(echo "$AKS_SUBNET_ID" \vert{} awk -F/ '{print $(NF-2)}')
VNET_RG=$(echo "$AKS_SUBNET_ID" \vert{} awk -F/ '{print $(NF-6)}')

echo "AKS Subnet ID:       $AKS_SUBNET_ID"
echo "VNet Name:           $VNET_NAME"
echo "VNet Resource Group: $VNET_RG"
```

---

## 8. Check VNet Address Space & Choose Application Gateway Subnet CIDR

```bash
echo "VNet Address Space:"
az network vnet show \
  --resource-group "$VNET_RG" \
  --name "$VNET_NAME" \
  --query addressSpace.addressPrefixes \
  --output table

echo "Existing Subnets:"
az network vnet subnet list \
  --resource-group "$VNET_RG" \
  --vnet-name "$VNET_NAME" \
  --query "[].{Name:name,AddressPrefix:addressPrefix}" \
  --output table
```

Pick an **unused `/24` CIDR** inside the VNet address space that does not overlap with any listed subnet, then set the variable:

```bash
# Replace with your verified unused CIDR
APPGW_SUBNET_CIDR="10.225.0.0/24"

echo "Selected AppGW Subnet CIDR: $APPGW_SUBNET_CIDR"
```

---

## 9. Check Current AGIC Add-on Status

```bash
AGIC_ENABLED=$(az aks show \
  --resource-group "$RESOURCE_GROUP" \
  --name "$AKS_NAME" \
  --query addonProfiles.ingressApplicationGateway.enabled \
  --output tsv)

if [ "$AGIC_ENABLED" = "true" ]; then
  echo "AGIC is already enabled. Inspect existing configuration before proceeding."
else
  echo "AGIC is not enabled. Safe to proceed to Section 10."
fi
```

---

## 10. Enable AGIC & Automatically Provision Application Gateway (L7 LB)

This command enables the managed AGIC add-on, creates the dedicated subnet, automatically provisions a new `Standard_v2` Application Gateway with a Public IP in `NODE_RG`, configures required permissions, and links AGIC to it.

```bash
az aks enable-addons \
  --resource-group "$RESOURCE_GROUP" \
  --name "$AKS_NAME" \
  --addons ingress-appgw \
  --appgw-name "$APPGW_NAME" \
  --appgw-subnet-cidr "$APPGW_SUBNET_CIDR"
```

*Wait for the command to finish (typically a few minutes).*

---

## 11. Verify AGIC Add-on & Retrieve Application Gateway ID

```bash
# Verify add-on configuration
az aks show \
  --resource-group "$RESOURCE_GROUP" \
  --name "$AKS_NAME" \
  --query addonProfiles.ingressApplicationGateway \
  --output json

# Store Application Gateway Resource ID and Resource Group
APPGW_ID=$(az aks show \
  --resource-group "$RESOURCE_GROUP" \
  --name "$AKS_NAME" \
  --query addonProfiles.ingressApplicationGateway.config.effectiveApplicationGatewayId \
  --output tsv)

APPGW_RG=$(echo "$APPGW_ID" | awk -F/ '{print $5}')

echo "Application Gateway ID: $APPGW_ID"
echo "Application Gateway RG: $APPGW_RG"
```

---

## 12. Verify Application Gateway SKU, Public IP & AGIC Pod

```bash
# Verify Application Gateway SKU (should be Standard_v2)
az network application-gateway show \
  --ids "$APPGW_ID" \
  --query sku \
  --output table

# Retrieve and display Public IP
PUBLIC_IP_ID=$(az network application-gateway show \
  --ids "$APPGW_ID" \
  --query "frontendIPConfigurations[0].publicIPAddress.id" \
  --output tsv)

APPGW_PUBLIC_IP=$(az network public-ip show \
  --ids "$PUBLIC_IP_ID" \
  --query ipAddress \
  --output tsv)

az network public-ip show \
  --ids "$PUBLIC_IP_ID" \
  --query "{name:name,ipAddress:ipAddress,sku:sku.name,allocation:publicIPAllocationMethod}" \
  --output table

# Connect to AKS and verify AGIC pod is Running
az aks get-credentials \
  --resource-group "$RESOURCE_GROUP" \
  --name "$AKS_NAME" \
  --overwrite-existing

kubectl get pods -n kube-system -l app=ingress-appgw
```

---

## 13. Deploy Sample Application & ClusterIP Service

Create `aspnetapp.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: aspnetapp
  labels:
    app: aspnetapp
spec:
  replicas: 2
  selector:
    matchLabels:
      app: aspnetapp
  template:
    metadata:
      labels:
        app: aspnetapp
    spec:
      containers:
        - name: aspnetapp
          image: [mcr.microsoft.com/dotnet/samples:aspnetapp](https://mcr.microsoft.com/dotnet/samples:aspnetapp)
          ports:
            - containerPort: 8080
---
apiVersion: v1
kind: Service
metadata:
  name: aspnetapp
spec:
  type: ClusterIP
  selector:
    app: aspnetapp
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8080
```

Apply and verify:

```bash
kubectl apply -f aspnetapp.yaml
kubectl get pods -l app=aspnetapp
kubectl get svc aspnetapp
```

---

## 14. Create Kubernetes Ingress

Create `ingress.yaml`:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: aspnetapp-ingress
  annotations:
    kubernetes.io/ingress.class: azure/application-gateway
spec:
  rules:
    - http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: aspnetapp
                port:
                  number: 80
```

Apply the Ingress:

```bash
kubectl apply -f ingress.yaml
```

---

## 15. Verify Routing & Test Externally

```bash
# Confirm Ingress received the Application Gateway Public IP
kubectl get ingress aspnetapp-ingress

# Check Application Gateway backend health
az network application-gateway show-backend-health \
  --ids "$APPGW_ID" \
  --output table

# Test external HTTP connectivity
echo "Testing http://$APPGW_PUBLIC_IP/"
curl -I "http://$APPGW_PUBLIC_IP/"
```

An `HTTP/1.1 200 OK` response confirms traffic is flowing from the internet through the automatically provisioned Azure Application Gateway (`Standard_v2`) and AGIC to your AKS pods.

### Troubleshooting

If the Ingress does not receive an IP or returns `502 Bad Gateway`:

```bash
# Inspect AGIC controller logs
kubectl logs -n kube-system -l app=ingress-appgw --tail=50

# Check Ingress events
kubectl describe ingress aspnetapp-ingress
```
