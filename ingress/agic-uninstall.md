# Complete Cleanup Guide: AGIC, Application Gateway & Sample App

> **Warning:** These commands permanently delete the sample app, Ingress, AGIC add-on, Application Gateway (`dev-k8s-appgw`), its Public IP, and the dedicated subnet created during deployment. They do **not** delete your AKS cluster (`dev-k8s-cluster`) or its existing VNet.

## 1. What Was Deployed (To Be Deleted)

| Layer | Resource | Name / Identifier | Location |
|---|---|---|---|
| **Kubernetes** | Ingress | `aspnetapp-ingress` | Default namespace |
| **Kubernetes** | Service (`ClusterIP`) | `aspnetapp` | Default namespace |
| **Kubernetes** | Deployment (2 replicas) | `aspnetapp` | Default namespace |
| **AKS Add-on** | AGIC Managed Add-on | `ingress-appgw` (pod in `kube-system`) | `dev-k8s-cluster` |
| **Azure Network** | Application Gateway (`Standard_v2`) | `dev-k8s-appgw` | `NODE_RG` (`MC_dev-env_dev-k8s-cluster_southindia`) |
| **Azure Network** | Public IP Address | Auto-created with AppGW | `NODE_RG` |
| **Azure Network** | Dedicated Subnet | Matching `APPGW_SUBNET_CIDR` (e.g., `10.225.0.0/24`) | AKS VNet |
| **Azure Identity** | Managed Identity | `ingressapplicationgateway-dev-k8s-cluster` | `NODE_RG` |

---

## 2. Set Environment Variables & Capture IDs Before Deleting

Run this **first** so you capture the exact Resource IDs (AppGW, Public IP, and Subnet) before disabling the add-on clears them from the AKS cluster config.

```bash
SUB_ID=$(az account show --query id --output tsv)
RESOURCE_GROUP="dev-env"
AKS_NAME="dev-k8s-cluster"

# Get AKS Node Resource Group
NODE_RG=$(az aks show \
  --resource-group "$RESOURCE_GROUP" \
  --name "$AKS_NAME" \
  --query "nodeResourceGroup" \
  --output tsv)

# Capture Application Gateway ID
APPGW_ID=$(az aks show \
  --resource-group "$RESOURCE_GROUP" \
  --name "$AKS_NAME" \
  --query "addonProfiles.ingressApplicationGateway.config.effectiveApplicationGatewayId" \
  --output tsv)

# Capture Public IP ID and Subnet ID attached to the AppGW
PUBLIC_IP_ID=$(az network application-gateway show \
  --ids "$APPGW_ID" \
  --query "frontendIPConfigurations[0].publicIPAddress.id" \
  --output tsv 2>/dev/null)

APPGW_SUBNET_ID=$(az network application-gateway show \
  --ids "$APPGW_ID" \
  --query "gatewayIPConfigurations[0].subnet.id" \
  --output tsv 2>/dev/null)

echo "NODE_RG:         $NODE_RG"
echo "APPGW_ID:        $APPGW_ID"
echo "PUBLIC_IP_ID:    $PUBLIC_IP_ID"
echo "APPGW_SUBNET_ID: $APPGW_SUBNET_ID"
```

*Verification:* Confirm that `NODE_RG` and `APPGW_ID` print non-empty values.

---

## 3. Delete Kubernetes Resources

```bash
# Delete Ingress, Service, and Deployment
kubectl delete ingress aspnetapp-ingress --ignore-not-found
kubectl delete svc aspnetapp --ignore-not-found
kubectl delete deployment aspnetapp --ignore-not-found

# Remove local YAML files (optional)
rm -f aspnetapp.yaml ingress.yaml
```

*Verification:* Run `kubectl get ingress,svc,deploy aspnetapp aspnetapp-ingress` and confirm none are found.

---

## 4. Disable the AGIC Managed Add-on

Disabling the add-on removes the `ingress-appgw` pod from `kube-system` and unlinks AKS from the Application Gateway. It does **not** automatically delete the Application Gateway resource itself.

```bash
az aks disable-addons \
  --resource-group "$RESOURCE_GROUP" \
  --name "$AKS_NAME" \
  --addons ingress-appgw
```

*Verification:*

```bash
kubectl get pods -n kube-system -l app=ingress-appgw
```

Confirm it returns `No resources found in kube-system namespace.`

---

## 5. Delete the Application Gateway (`Standard_v2`)

```bash
if [ -n "$APPGW_ID" ]; then
  az network application-gateway delete --ids "$APPGW_ID"
else
  # Fallback if APPGW_ID was empty
  az network application-gateway delete \
    --resource-group "$NODE_RG" \
    --name "dev-k8s-appgw"
fi
```

*Verification:* Run `az network application-gateway list --resource-group "$NODE_RG" --output table` and confirm `dev-k8s-appgw` is gone.

---

## 6. Delete the Auto-Created Public IP

Wait for Step 5 to finish so the Public IP is detached, then delete it:

```bash
if [ -n "$PUBLIC_IP_ID" ]; then
  az network public-ip delete --ids "$PUBLIC_IP_ID"
fi
```

*Verification:* Run `az network public-ip list --resource-group "$NODE_RG" --output table` and confirm the AppGW Public IP is no longer listed.

---

## 7. Delete the Dedicated Application Gateway Subnet

Once the Application Gateway is deleted, the subnet is no longer in use and can be removed:

```bash
if [ -n "$APPGW_SUBNET_ID" ]; then
  az network vnet subnet delete --ids "$APPGW_SUBNET_ID"
fi
```

*Verification:* Run `az network vnet subnet show --ids "$APPGW_SUBNET_ID"` (it should return a `ResourceNotFound` error).

---

## 8. (Optional) Remove Residual AGIC Managed Identity

When the add-on is disabled, Azure typically leaves behind or cleans up the `ingressapplicationgateway-<cluster-name>` identity. To check and delete it if it still exists:

```bash
AGIC_IDENTITY="ingressapplicationgateway-${AKS_NAME}"

az identity delete \
  --resource-group "$NODE_RG" \
  --name "$AGIC_IDENTITY" 2>/dev/null || echo "Identity already removed."
```

*Verification:* Run `az identity list --resource-group "$NODE_RG" --output table` and confirm `ingressapplicationgateway-dev-k8s-cluster` is not present.
