# Complete AGIC & Application Gateway Cleanup on Existing AKS

This runbook removes everything created during the AGIC deployment while leaving your existing AKS cluster (`dev-k8s-cluster`) intact:
- Sample Kubernetes resources (`Ingress`, `Service`, `Deployment`)
- AGIC managed add-on on AKS
- Auto-provisioned Application Gateway (`dev-k8s-appgw`)
- Auto-created Public IP address
- Auto-created dedicated subnet (`dev-k8s-appgw-subnet` / `10.225.0.0/24`)

---

## 1. Set Variables & Discover Resources

```bash
SUB_ID=$(az account show --query id --output tsv)
RESOURCE_GROUP="dev-env"
AKS_NAME="dev-k8s-cluster"
APPGW_NAME="dev-k8s-appgw"
APPGW_SUBNET_NAME="dev-k8s-appgw-subnet"

AKS_URL="[https://management.azure.com/subscriptions/$SUB_ID/resourceGroups/$RESOURCE_GROUP/providers/Microsoft.ContainerService/managedClusters/$AKS_NAME?api-version=2026-06-01](https://management.azure.com/subscriptions/$SUB_ID/resourceGroups/$RESOURCE_GROUP/providers/Microsoft.ContainerService/managedClusters/$AKS_NAME?api-version=2026-06-01)"

NODE_RG=$(az rest --method get --url "$AKS_URL" --query "properties.nodeResourceGroup" --output tsv)

APPGW_ID=$(az rest --method get --url "$AKS_URL" \
  --query "properties.addonProfiles.ingressApplicationGateway.config.effectiveApplicationGatewayId" \
  --output tsv)

PUBLIC_IP_ID=""
if [ -n "$APPGW_ID" ]; then
  PUBLIC_IP_ID=$(az rest --method get \
    --url "[https://management.azure.com](https://management.azure.com)${APPGW_ID}?api-version=2024-07-01" \
    --query "properties.frontendIPConfigurations[0].properties.publicIPAddress.id" \
    --output tsv)
fi

# Discover VNet name and resource group
AKS_SUBNET_ID=$(az rest --method get --url "$AKS_URL" \
  --query "properties.agentPoolProfiles[0].vnetSubnetID" --output tsv)

if [ -z "$AKS_SUBNET_ID" ]; then
  AKS_SUBNET_ID=$(az vmss list --resource-group "$NODE_RG" \
    --query "[0].virtualMachineProfile.networkProfile.networkInterfaceConfigurations[0].ipConfigurations[0].subnet.id" \
    --output tsv)
fi

VNET_NAME=$(echo "$AKS_SUBNET_ID" \vert{} awk -F/ '{print $(NF-2)}')
VNET_RG=$(echo "$AKS_SUBNET_ID" \vert{} awk -F/ '{print $(NF-6)}')

echo "Node RG:      $NODE_RG"
echo "AppGW ID:     $APPGW_ID"
echo "Public IP ID: $PUBLIC_IP_ID"
echo "VNet:         $VNET_NAME ($VNET_RG)"
```

---

## 2. Delete Kubernetes Resources

Remove the Ingress first so AGIC stops reconciling it, then delete the sample Service and Deployment:

```bash
kubectl delete ingress aspnetapp-ingress --ignore-not-found
kubectl delete svc aspnetapp --ignore-not-found
kubectl delete deployment aspnetapp --ignore-not-found

# Optional: remove local YAML files if present
rm -f aspnetapp.yaml ingress.yaml app-and-ingress.yaml
```

---

## 3. Disable AGIC Add-on on AKS

```bash
az aks disable-addons \
  --resource-group "$RESOURCE_GROUP" \
  --name "$AKS_NAME" \
  --addons ingress-appgw
```

*Wait for the command to finish (typically 1–2 minutes). Disabling the add-on removes the AGIC pod from `kube-system` but does **not** automatically delete the Application Gateway, Public IP, or subnet.*

---

## 4. Delete the Application Gateway (L7 LB)

```bash
if [ -n "$APPGW_ID" ]; then
  az rest \
    --method delete \
    --url "[https://management.azure.com](https://management.azure.com)${APPGW_ID}?api-version=2024-07-01"
else
  az rest \
    --method delete \
    --url "[https://management.azure.com/subscriptions/$SUB_ID/resourceGroups/$NODE_RG/providers/Microsoft.Network/applicationGateways/$APPGW_NAME?api-version=2024-07-01](https://management.azure.com/subscriptions/$SUB_ID/resourceGroups/$NODE_RG/providers/Microsoft.Network/applicationGateways/$APPGW_NAME?api-version=2024-07-01)"
fi
```

*Wait for the Application Gateway deletion to complete (typically 2–5 minutes) before deleting the Public IP or subnet.*

Verify it is deleted:

```bash
az rest \
  --method get \
  --url "[https://management.azure.com/subscriptions/$SUB_ID/resourceGroups/$NODE_RG/providers/Microsoft.Network/applicationGateways?api-version=2024-07-01](https://management.azure.com/subscriptions/$SUB_ID/resourceGroups/$NODE_RG/providers/Microsoft.Network/applicationGateways?api-version=2024-07-01)" \
  --query "value[].{Name:name,State:properties.provisioningState}" \
  --output table
```

---

## 5. Delete the Orphaned Public IP Address

```bash
if [ -n "$PUBLIC_IP_ID" ]; then
  az rest \
    --method delete \
    --url "[https://management.azure.com](https://management.azure.com)${PUBLIC_IP_ID}?api-version=2024-07-01"
else
  echo "No PUBLIC_IP_ID captured. Check remaining Public IPs in $NODE_RG below."
fi

# Verify no orphaned AppGW Public IP remains in NODE_RG
az rest \
  --method get \
  --url "[https://management.azure.com/subscriptions/$SUB_ID/resourceGroups/$NODE_RG/providers/Microsoft.Network/publicIPAddresses?api-version=2024-07-01](https://management.azure.com/subscriptions/$SUB_ID/resourceGroups/$NODE_RG/providers/Microsoft.Network/publicIPAddresses?api-version=2024-07-01)" \
  --query "value[].{Name:name,IP:properties.ipAddress}" \
  --output table
```

*(Note: Leave the default Kubernetes outbound Public IP intact.)*

---

## 6. Delete the Dedicated Application Gateway Subnet

```bash
az network vnet subnet delete \
  --resource-group "$VNET_RG" \
  --vnet-name "$VNET_NAME" \
  --name "$APPGW_SUBNET_NAME"
```

Verify only the original subnets remain (`aks-subnet`, `aks-appgateway`, `aks-virtualkubelet`):

```bash
az network vnet subnet list \
  --resource-group "$VNET_RG" \
  --vnet-name "$VNET_NAME" \
  --query "[].{Name:name,AddressPrefix:addressPrefix}" \
  --output table
```

---

## 7. Final Verification

```bash
# 1. Confirm AGIC add-on is disabled
az rest --method get --url "$AKS_URL" \
  --query "properties.addonProfiles.ingressApplicationGateway.enabled" \
  --output tsv

# 2. Confirm AGIC pod is gone from kube-system
kubectl get pods -n kube-system -l app=ingress-appgw

# 3. Confirm sample app and ingress are gone
kubectl get ingress,svc,deployment -l app=aspnetapp
```
