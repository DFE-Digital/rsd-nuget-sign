# RSD NuGet Signing with Azure Key Vault GitHub Workflow

A reusable GitHub Workflow for signing NuGet packages (`.nupkg`) using a Code Signing certificate stored in Azure Key Vault

The workflow uses:

- dotnet/sign for package signing
- Azure Key Vault for secure key storage
- GitHub OIDC for authentication

## Overview

The workflow is designed to be called from other repositories. It:

- Downloads previously built NuGet package artifacts
- Authenticates to Azure using OIDC
- Signs packages using a Key Vault certificate
- Uploads the signed packages as artifacts

## Azure Setup

1. Create or Use an Entra Application

- Register an application in Microsoft Entra ID
- Create a federated credential for your GitHub repository and environment

2. Grant RBAC Key Vault Access

- Key Vault Reader
- Key Vault Crypto User

3. Store a Code Signing Certificate within Azure Key Vault

## Usage

```
jobs:
  build:
    runs-on: windows-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-dotnet@v4
        with:
          dotnet-version: 10.0.x

      - run: dotnet restore
      - run: dotnet build --configuration Release --no-restore
      - run: dotnet pack --configuration Release --no-build --output ./artifacts

      - uses: actions/upload-artifact@v4
        with:
          name: nuget-packages
          path: ./artifacts/*.nupkg

  sign:
    uses: DFE-Digital/rsd-nuget-sign/.github/workflows/sign@v1.2.1
    with:
      artifact-name: nuget-packages
      artifact-path: ./artifacts
      package-glob: "*.nupkg"
      publisher-name: ${{ secrets.SIGNING_PUBLISHER_NAME }}
      description: ${{ secrets.SIGNING_DESCRIPTION }}
      description-url: ${{ secrets.SIGNING_DESCRIPTION_URL }}
      azure-key-vault-url: ${{ secrets.SIGNING_AZURE_KEY_VAULT_URL }}
      azure-key-vault-certificate: ${{ secrets.SIGNING_AZURE_KEY_VAULT_CERTIFICATE_NAME }}
    secrets:
      azure-client-id: ${{ secrets.SIGNING_AZURE_CLIENT_ID }}
      azure-tenant-id: ${{ secrets.SIGNING_AZURE_TENANT_ID }}
      azure-subscription-id: ${{ secrets.SIGNING_AZURE_SUBSCRIPTION_ID }}

publish:
    needs: sign
    runs-on: ubuntu-latest

    steps:
      - name: Validate NuGet API key
        env:
          NUGET_API_KEY: ${{ secrets.NUGET_API_KEY }}
        run: |
          if [ -z "$NUGET_API_KEY" ]; then
            echo "The NUGET_API_KEY secret is required to publish this package."
            exit 1
          fi

      - uses: actions/setup-dotnet@v4
        with:
          dotnet-version: 10.0.x

      - uses: actions/download-artifact@v4
        with:
          name: nuget-package-signed
          path: ./artifacts

      - name: Push package to NuGet
        env:
          NUGET_API_KEY: ${{ secrets.NUGET_API_KEY }}
        run: dotnet nuget push "./artifacts/*.nupkg" \
               --api-key "$NUGET_API_KEY" \
               --source https://api.nuget.org/v3/index.json \
               --skip-duplicate
```
