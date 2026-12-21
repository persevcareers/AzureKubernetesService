# Complete Cleanup Guide: AGIC, Application Gateway & Sample App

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
| **Azure Identity** | Managed Identity | `ingressapplicationgateway-dev-k8s-cluster` (optional/auto) | `NODE_RG` |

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
