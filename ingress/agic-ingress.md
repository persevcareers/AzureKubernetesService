# AGIC Deployment on Existing AKS (Auto-Provisioned Application Gateway L7 LB)

## Architecture

```text
Data Path (User Traffic):
  Internet -> Public IP -> Azure Application Gateway (Standard_v2, L7 LB) -> AKS Pods

Control Path (Config Sync):
  Ingress YAML -> AGIC Pod (kube-system) -> Azure ARM API -> Updates App Gateway rules
```

**Networking Rules:**
- Requires a **dedicated, unused `/24` subnet** in the existing AKS VNet (do not use `aks-appgateway` / `10.238.0.0/24`).
- **Do not pre-create the subnet**; `--appgw-subnet-cidr` creates it automatically.

---

## 1. Set Variables

```bash
SUB_ID=$(az account show --query id --output tsv)
RESOURCE_GROUP="dev-env"
AKS_NAME="dev-k8s-cluster"
APPGW_NAME="dev-k8s-appgw"
AKS_API="2026-06-01"
NET_API="2024-07-01"
AKS_URL="[https://management.azure.com/subscriptions/$SUB_ID/resourceGroups/$RESOURCE_GROUP/providers/Microsoft.ContainerService/managedClusters/$AKS_NAME?api-version=$AKS_API](https://management.azure.com/subscriptions/$SUB_ID/resourceGroups/$RESOURCE_GROUP/providers/Microsoft.ContainerService/managedClusters/$AKS_NAME?api-version=$AKS_API)"

# Discover Node RG and AKS VNet/Subnet
NODE_RG=$(az rest --method get --url "$AKS_URL" --query "properties.nodeResourceGroup" --output tsv)
AKS_SUBNET_ID=$(az rest --method get --url "$AKS_URL" --query "properties.agentPoolProfiles[0].vnetSubnetID" --output tsv)

if [ -z "$AKS_SUBNET_ID" ]; then
  AKS_SUBNET_ID=$(az vmss list --resource-group "$NODE_RG" \
    --query "[0].virtualMachineProfile.networkProfile.networkInterfaceConfigurations[0].ipConfigurations[0].subnet.id" \
    --output tsv)
fi

VNET_NAME=$(echo "$AKS_SUBNET_ID" \vert{} awk -F/ '{print $(NF-2)}')
VNET_RG=$(echo "$AKS_SUBNET_ID" \vert{} awk -F/ '{print $(NF-6)}')

echo "Node RG: $NODE_RG | VNet: $VNET_NAME ($VNET_RG)"
```

---

## 2. Check VNet Space & Set AppGW Subnet CIDR

```bash
az rest --method get \
  --url "[https://management.azure.com/subscriptions/$SUB_ID/resourceGroups/$VNET_RG/providers/Microsoft.Network/virtualNetworks/$VNET_NAME?api-version=$NET_API](https://management.azure.com/subscriptions/$SUB_ID/resourceGroups/$VNET_RG/providers/Microsoft.Network/virtualNetworks/$VNET_NAME?api-version=$NET_API)" \
  --query "properties.addressSpace.addressPrefixes" --output table

az network vnet subnet list \
  --resource-group "$VNET_RG" \
  --vnet-name "$VNET_NAME" \
  --query "[].{Name:name,AddressPrefix:addressPrefix}" --output table

# Set an unused /24 CIDR from the VNet address space
APPGW_SUBNET_CIDR="10.225.0.0/24"
```

---

## 3. Enable AGIC & Auto-Provision Application Gateway

```bash
az aks enable-addons \
  --resource-group "$RESOURCE_GROUP" \
  --name "$AKS_NAME" \
  --addons ingress-appgw \
  --appgw-name "$APPGW_NAME" \
  --appgw-subnet-cidr "$APPGW_SUBNET_CIDR"
```

*Takes a few minutes to create the subnet, `Standard_v2` App Gateway, Public IP, and AGIC pod.*

---

## 4. Verify AGIC, App Gateway & Public IP

```bash
APPGW_ID=$(az rest --method get --url "$AKS_URL" \
  --query "properties.addonProfiles.ingressApplicationGateway.config.effectiveApplicationGatewayId" \
  --output tsv)

PUBLIC_IP_ID=$(az rest --method get \
  --url "[https://management.azure.com](https://management.azure.com)${APPGW_ID}?api-version=$NET_API" \
  --query "properties.frontendIPConfigurations[0].properties.publicIPAddress.id" \
  --output tsv)

APPGW_PUBLIC_IP=$(az rest --method get \
  --url "[https://management.azure.com](https://management.azure.com)${PUBLIC_IP_ID}?api-version=$NET_API" \
  --query "properties.ipAddress" --output tsv)

echo "AppGW ID:  $APPGW_ID"
echo "Public IP: $APPGW_PUBLIC_IP"

az aks get-credentials --resource-group "$RESOURCE_GROUP" --name "$AKS_NAME" --overwrite-existing
kubectl get pods -n kube-system -l app=ingress-appgw
```

---

## 5. Deploy Sample App & Ingress

Save as `app-and-ingress.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: aspnetapp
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
---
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

Apply and test:

```bash
kubectl apply -f app-and-ingress.yaml
kubectl get ingress aspnetapp-ingress

az network application-gateway show-backend-health --ids "$APPGW_ID" --output table
curl -I "http://$APPGW_PUBLIC_IP/"
```

---

## Troubleshooting

```bash
# If you hit a stale NGINX webhook error
kubectl delete validatingwebhookconfiguration ingress-nginx-admission

# Inspect AGIC logs and Ingress events
kubectl logs -n kube-system -l app=ingress-appgw --tail=50
kubectl describe ingress aspnetapp-ingress
```
