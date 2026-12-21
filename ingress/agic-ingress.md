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
| Deployment Method | Azure CLI (`az` / `az rest`) + `kubectl` |
| NGINX Ingress Controller | Not required |
| Helm | Not required |

### Architecture

```text
Data Path (User Traffic):
  Internet -> Public IP -> Azure Application Gateway (Standard_v2, L7 LB) -> AKS Pods (directly)

Control Path (Configuration Sync):
  Ingress YAML -> AGIC Pod (in kube-system) -> Azure ARM API -> Updates Application Gateway rules
```

---

## 2. Prerequisites & Networking Requirements

Required:
- Existing AKS cluster (`dev-k8s-cluster` in `dev-env`).
- Azure CLI (`az`) and `kubectl` installed locally (or Azure Cloud Shell).
- Permissions to enable AKS add-ons, create subnets/resources, and assign roles.

Networking Rules:
- Application Gateway requires a **dedicated subnet** inside the existing AKS VNet.
- The subnet CIDR must belong to the VNet address space and **must not overlap** with any existing subnet.
- Do **not** use the reserved `aks-appgateway` (`10.238.0.0/24`) subnet (reserved for Application Gateway for Containers).
- Microsoft generally recommends a **`/24` subnet** (251 usable IPs) for Application Gateway v2 to accommodate autoscaling.
- **Do not pre-create the subnet** when using `--appgw-subnet-cidr`; Azure creates it automatically.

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
SUB_ID=$(az account show --query id --output tsv)
RESOURCE_GROUP="dev-env"
AKS_NAME="dev-k8s-cluster"
APPGW_NAME="dev-k8s-appgw"

# Verify cluster access
az rest \
  --method get \
  --url "[https://management.azure.com/subscriptions/$SUB_ID/resourceGroups/$RESOURCE_GROUP/providers/Microsoft.ContainerService/managedClusters/$AKS_NAME?api-version=2026-06-01](https://management.azure.com/subscriptions/$SUB_ID/resourceGroups/$RESOURCE_GROUP/providers/Microsoft.ContainerService/managedClusters/$AKS_NAME?api-version=2026-06-01)" \
  --query "{name:name,location:location,provisioningState:properties.provisioningState}" \
  --output table
```

---

## 5. Identify AKS Node Resource Group

The automatically provisioned Application Gateway will be placed inside the AKS-managed node resource group.

```bash
NODE_RG=$(az rest \
  --method get \
  --url "[https://management.azure.com/subscriptions/$SUB_ID/resourceGroups/$RESOURCE_GROUP/providers/Microsoft.ContainerService/managedClusters/$AKS_NAME?api-version=2026-06-01](https://management.azure.com/subscriptions/$SUB_ID/resourceGroups/$RESOURCE_GROUP/providers/Microsoft.ContainerService/managedClusters/$AKS_NAME?api-version=2026-06-01)" \
  --query "properties.nodeResourceGroup" \
  --output tsv)

echo "AKS Resource Group:      $RESOURCE_GROUP"
echo "AKS Node Resource Group: $NODE_RG"
```

---

## 6. Inspect AKS Networking Configuration

```bash
echo "Network Plugin:"
az rest \
  --method get \
  --url "[https://management.azure.com/subscriptions/$SUB_ID/resourceGroups/$RESOURCE_GROUP/providers/Microsoft.ContainerService/managedClusters/$AKS_NAME?api-version=2026-06-01](https://management.azure.com/subscriptions/$SUB_ID/resourceGroups/$RESOURCE_GROUP/providers/Microsoft.ContainerService/managedClusters/$AKS_NAME?api-version=2026-06-01)" \
  --query "properties.networkProfile.networkPlugin" \
  --output tsv

echo "Network Mode:"
az rest \
  --method get \
  --url "[https://management.azure.com/subscriptions/$SUB_ID/resourceGroups/$RESOURCE_GROUP/providers/Microsoft.ContainerService/managedClusters/$AKS_NAME?api-version=2026-06-01](https://management.azure.com/subscriptions/$SUB_ID/resourceGroups/$RESOURCE_GROUP/providers/Microsoft.ContainerService/managedClusters/$AKS_NAME?api-version=2026-06-01)" \
  --query "properties.networkProfile.networkMode" \
  --output tsv

echo "Network Policy:"
az rest \
  --method get \
  --url "[https://management.azure.com/subscriptions/$SUB_ID/resourceGroups/$RESOURCE_GROUP/providers/Microsoft.ContainerService/managedClusters/$AKS_NAME?api-version=2026-06-01](https://management.azure.com/subscriptions/$SUB_ID/resourceGroups/$RESOURCE_GROUP/providers/Microsoft.ContainerService/managedClusters/$AKS_NAME?api-version=2026-06-01)" \
  --query "properties.networkProfile.networkPolicy" \
  --output tsv

echo "Node Pools:"
az rest \
  --method get \
  --url "[https://management.azure.com/subscriptions/$SUB_ID/resourceGroups/$RESOURCE_GROUP/providers/Microsoft.ContainerService/managedClusters/$AKS_NAME?api-version=2026-06-01](https://management.azure.com/subscriptions/$SUB_ID/resourceGroups/$RESOURCE_GROUP/providers/Microsoft.ContainerService/managedClusters/$AKS_NAME?api-version=2026-06-01)" \
  --query "properties.agentPoolProfiles[].{name:name,mode:mode,count:count,vnetSubnetId:vnetSubnetID}" \
  --output table
```

---

## 7. Discover AKS VNet and Node Subnet

```bash
# Step 1: Try reading subnet ID from AKS node pool config
AKS_SUBNET_ID=$(az rest \
  --method get \
  --url "[https://management.azure.com/subscriptions/$SUB_ID/resourceGroups/$RESOURCE_GROUP/providers/Microsoft.ContainerService/managedClusters/$AKS_NAME?api-version=2026-06-01](https://management.azure.com/subscriptions/$SUB_ID/resourceGroups/$RESOURCE_GROUP/providers/Microsoft.ContainerService/managedClusters/$AKS_NAME?api-version=2026-06-01)" \
  --query "properties.agentPoolProfiles[0].vnetSubnetID" \
  --output tsv)

# Step 2: Fallback to VMSS NICs if vnetSubnetID is empty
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
az rest \
  --method get \
  --url "[https://management.azure.com/subscriptions/$SUB_ID/resourceGroups/$VNET_RG/providers/Microsoft.Network/virtualNetworks/$VNET_NAME?api-version=2024-07-01](https://management.azure.com/subscriptions/$SUB_ID/resourceGroups/$VNET_RG/providers/Microsoft.Network/virtualNetworks/$VNET_NAME?api-version=2024-07-01)" \
  --query "properties.addressSpace.addressPrefixes" \
  --output table

echo "Existing Subnets:"
az network vnet subnet list \
  --resource-group "$VNET_RG" \
  --vnet-name "$VNET_NAME" \
  --query "[].{Name:name,AddressPrefix:addressPrefix}" \
  --output table
```

Pick an **unused `/24` CIDR** inside the VNet address space that does not overlap with any listed subnet (avoid `aks-subnet`, `aks-appgateway`, and `aks-virtualkubelet`), then set the variable:

```bash
# Replace with your verified unused CIDR
APPGW_SUBNET_CIDR="10.225.0.0/24"

echo "Selected AppGW Subnet CIDR: $APPGW_SUBNET_CIDR"
```

---

## 9. Check Current AGIC Add-on Status

```bash
AGIC_ENABLED=$(az rest \
  --method get \
  --url "[https://management.azure.com/subscriptions/$SUB_ID/resourceGroups/$RESOURCE_GROUP/providers/Microsoft.ContainerService/managedClusters/$AKS_NAME?api-version=2026-06-01](https://management.azure.com/subscriptions/$SUB_ID/resourceGroups/$RESOURCE_GROUP/providers/Microsoft.ContainerService/managedClusters/$AKS_NAME?api-version=2026-06-01)" \
  --query "properties.addonProfiles.ingressApplicationGateway.enabled" \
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
az rest \
  --method get \
  --url "[https://management.azure.com/subscriptions/$SUB_ID/resourceGroups/$RESOURCE_GROUP/providers/Microsoft.ContainerService/managedClusters/$AKS_NAME?api-version=2026-06-01](https://management.azure.com/subscriptions/$SUB_ID/resourceGroups/$RESOURCE_GROUP/providers/Microsoft.ContainerService/managedClusters/$AKS_NAME?api-version=2026-06-01)" \
  --query "properties.addonProfiles.ingressApplicationGateway" \
  --output json

# Store Application Gateway Resource ID and Resource Group
APPGW_ID=$(az rest \
  --method get \
  --url "[https://management.azure.com/subscriptions/$SUB_ID/resourceGroups/$RESOURCE_GROUP/providers/Microsoft.ContainerService/managedClusters/$AKS_NAME?api-version=2026-06-01](https://management.azure.com/subscriptions/$SUB_ID/resourceGroups/$RESOURCE_GROUP/providers/Microsoft.ContainerService/managedClusters/$AKS_NAME?api-version=2026-06-01)" \
  --query "properties.addonProfiles.ingressApplicationGateway.config.effectiveApplicationGatewayId" \
  --output tsv)

APPGW_RG=$(echo "$APPGW_ID" | awk -F/ '{print $5}')

echo "Application Gateway ID: $APPGW_ID"
echo "Application Gateway RG: $APPGW_RG"
```

---

## 12. Verify Application Gateway SKU, Public IP & AGIC Pod

```bash
# Verify Application Gateway SKU (should be Standard_v2)
az rest \
  --method get \
  --url "[https://management.azure.com](https://management.azure.com)${APPGW_ID}?api-version=2024-07-01" \
  --query "properties.sku" \
  --output table

# Retrieve and display Public IP
PUBLIC_IP_ID=$(az rest \
  --method get \
  --url "[https://management.azure.com](https://management.azure.com)${APPGW_ID}?api-version=2024-07-01" \
  --query "properties.frontendIPConfigurations[0].properties.publicIPAddress.id" \
  --output tsv)

APPGW_PUBLIC_IP=$(az rest \
  --method get \
  --url "[https://management.azure.com](https://management.azure.com)${PUBLIC_IP_ID}?api-version=2024-07-01" \
  --query "properties.ipAddress" \
  --output tsv)

az rest \
  --method get \
  --url "[https://management.azure.com](https://management.azure.com)${PUBLIC_IP_ID}?api-version=2024-07-01" \
  --query "{name:name,ipAddress:properties.ipAddress,sku:sku.name,allocation:properties.publicIPAllocationMethod}" \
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
spec:
  ingressClassName: azure-application-gateway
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

*(If you hit a stale `validate.nginx.ingress.kubernetes.io` webhook error from a previous NGINX installation, run `kubectl delete validatingwebhookconfiguration ingress-nginx-admission` and re-apply.)*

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

An `HTTP/1.1 200 OK` response confirms traffic is flowing from the internet through the automatically provisioned Azure Application Gateway (`Standard_v2`) directly to your AKS pods.

### Troubleshooting

If the Ingress does not receive an IP or returns `502 Bad Gateway`:

```bash
# Inspect AGIC controller logs
kubectl logs -n kube-system -l app=ingress-appgw --tail=50

# Check Ingress events
kubectl describe ingress aspnetapp-ingress
```
