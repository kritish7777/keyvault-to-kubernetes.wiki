## Azure Key Vault to Kubernetes Secrets via CSI Driver
This guide explains how to securely retrieve secrets from Azure Key Vault and inject them as environment variables into Kubernetes (AKS) pods using the Secrets Store CSI Driver and Azure Key Vault Provider.

### Step 1: Enable the Azure Key Vault Secrets Provider Add-On
1. Run the following command to enable the add-on:
*     az aks enable-addons --addons azure-keyvault-secrets-provider \
      --name <your-aks-cluster-name> \
      --resource-group <your-resource-group>

Example:
*     az aks enable-addons --addons azure-keyvault-secrets-provider --name myAKSCluster --resource-group myResourceGroup

2. Verify the installation:
*     kubectl get pods -n kube-system -l app=secrets-store-csi-driver
      kubectl get pods -n kube-system -l app=secrets-store-provider-azure

Expected output: Both the CSI driver and Azure provider pods should be in Running state.
*     NAME                                     READY   STATUS    RESTARTS   AGE
      aks-secrets-store-csi-driver-4vpkj       3/3     Running   2          4m25s
      aks-secrets-store-csi-driver-ctjq6       3/3     Running   2          4m21s
      aks-secrets-store-csi-driver-tlvlq       3/3     Running   2          4m24s
      aks-secrets-store-provider-azure-5p4nb   1/1     Running   0          4m21s
      aks-secrets-store-provider-azure-6pqmv   1/1     Running   0          4m24s
      aks-secrets-store-provider-azure-f5qlm   1/1     Running   0          4m25s

### Step 2:  Grant Key Vault Access to AKS Managed Identity
1. Get the User-Assigned Managed Identity created by the add-on: (This returns the clientId.)
*     az aks show -g <ResourceGroup> -n <AKSClusterName> --query addonProfiles.azureKeyvaultSecretsProvider.identity.clientId -o tsv

2. Grant Key Vault permissions to this identity:
*     az keyvault set-policy --name <KeyVaultName> \
      --secret-permissions get \
      --spn <clientId-generated-from-above-step>

Example:
*     az keyvault set-policy --name myKeyVault --secret-permissions get --spn a1b2c3d4-1234-5678-9101-abcdef123456

### Step 3: Create a SecretProviderClass
https://github.com/kritish7777/keyvault-to-kubernetes/blob/main/secret-provider.yaml

### Step 4: Mount Secrets in a Pod
https://github.com/kritish7777/keyvault-to-kubernetes/blob/main/deployment.yaml

