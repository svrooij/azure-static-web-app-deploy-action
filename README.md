# 🚀 Azure Static Web Apps Deploy (Small)

A lightweight GitHub Action to deploy your Azure Static Web App using the [SWA CLI](https://azure.github.io/static-web-apps-cli/docs/cli/swa-deploy).
No official [Azure Static Web Apps Action](https://github.com/marketplace/actions/azure-static-web-apps-deploy) required.



## ✨ Features

- ⚡ Fast, minimal, and easy to use
- 🔑 Supports both federated credentials (recommended) and deployment token (why?)
- 📦 Installs and uses the [SWA CLI](https://github.com/Azure/static-web-apps-cli)

## 🔑 Authentication

You can authenticate using either:

- **[Federated credentials](#️-usage-federated-credentials)** (recommended): Provide `tenant_id`, `client_id`, and `static_web_app_name`.
- **[Deployment token](#️-usage-token)**: Provide `azure_static_web_apps_api_token`.


## 🛠️ Usage federated credentials

```yaml
- name: Deploy to Azure Static Web Apps
  uses: svrooij/azure-static-web-app-deploy-action@main      # Replace 'main' with a specific tag for security reasons
  with:
    tenant_id: ${{ secrets.AZURE_TENANT_ID }}                # Required for federated credentials
    client_id: ${{ secrets.AZURE_CLIENT_ID }}                # Required for federated credentials
    static_web_app_name: <your-swa-name>                     # Required for federated credentials
    subscription_id: ${{ secrets.AZURE_TENANT_ID }}          # Optional, but suggested for federated credentials
    app_location: '.'                                        # Optional, default '.'
    api_location: ''                                         # Optional, default ''
    api_language: ''                                         # Optional, e.g. 'node', 'python', 'dotnet-isolated'
    api_version: ''                                          # Optional, e.g. '20' for Node 20
    swa_environment: 'production'                            # Optional, default 'production'
    swa_config_directory: ''                                 # Optional, default ''
```

### 📥 Inputs federated credentials

| Name                           | Description                                                      | Required | Default      |
|--------------------------------|------------------------------------------------------------------|----------|--------------|
| `tenant_id`                    | The Azure Tenant ID                                              | Yes      | `''`         |
| `client_id`                    | The Azure Client ID                                              | Yes      | `''`         |
| `static_web_app_name`          | The name of the Azure Static Web App                             | Yes      | `''`         |
| `subscription_id`              | The Azure Subscription ID                                        | No       | `''`         |
| `app_location`                 | The location of the app to deploy (relative path)                | No       | `'.'`        |
| `api_location`                 | The location of the API to deploy (relative path)                | No       | `''`         |
| `api_language`                 | The language/runtime for the API (e.g. `node`, `python`, `dotnet-isolated`) | No | `''` |
| `api_version`                  | The version of the API language/runtime (e.g. `20` for Node 20)  | No       | `''`         |
| `swa_environment`              | The environment to deploy to                                     | No       | `'production'`|
| `swa_config_directory`         | Folder containing the `staticwebapp.config.json` file            | No       | `''`|


## 🛠️ Usage token

> [!WARNING]
> Using an API token is less secure than federated credentials. This static secret can leak and your can generate a new one in the Azure portal, meaning you have to change the secret in your repository settings.

```yaml
- name: Deploy to Azure Static Web Apps
  uses: svrooij/azure-static-web-app-deploy-action@main      # Replace 'main' with a specific tag for security reasons
  with:
    azure_static_web_apps_api_token: ${{ secrets.AZURE_STATIC_WEB_APPS_API_TOKEN }} # Required if not using federated credentials
    app_location: '.'                                        # Optional, default '.'
    api_location: ''                                         # Optional, default ''
    api_language: ''                                         # Optional, e.g. 'node', 'python', 'dotnet-isolated'
    api_version: ''                                          # Optional, e.g. '20' for Node 20
    swa_environment: 'production'                            # Optional, default 'production'
    swa_config_directory: ''                                 # Optional, default ''
```

### 📥 Inputs token

| Name                           | Description                                                      | Required | Default      |
|--------------------------------|------------------------------------------------------------------|----------|--------------|
| `azure_static_web_apps_api_token` | The API token for Azure Static Web Apps                       | Yes      | `''`         |
| `app_location`                 | The location of the app to deploy (relative path)                | No       | `'.'`        |
| `api_location`                 | The location of the API to deploy (relative path)                | No       | `''`         |
| `api_language`                 | The language/runtime for the API (e.g. `node`, `python`, `dotnet-isolated`) | No | `''` |
| `api_version`                  | The version of the API language/runtime (e.g. `20` for Node 20)  | No       | `''`         |
| `swa_environment`              | The environment to deploy to                                     | No       | `'production'`|
| `swa_config_directory`         | Folder containing the `staticwebapp.config.json` file            | No       | `''`|

---

## 📝 Example Workflow

```yaml
name: 🚀 Deploy to SWA

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - name: Deploy to Azure Static Web Apps 🚀
        uses: svrooij/azure-static-web-app-deploy-action@main # Replace 'main' with a specific tag for security reasons
        with:
          tenant_id: ${{ secrets.AZURE_TENANT_ID }} # be sure to set this secret in your repository settings
          client_id: ${{ secrets.AZURE_CLIENT_ID }} # be sure to set this secret in your repository settings
          subscription_id: ${{ secrets.AZURE_SUBSCRIPTION_ID }} # be sure to set this secret in your repository settings, optional but recommended
          static_web_app_name: <your-swa-name>
          app_location: '.'
          api_location: ''
          swa_environment: 'production'
```

---

## 📚 License

[MIT](LICENSE)

Copyright (c) 2025 Stephan van Rooij

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

---

## 💬 Feedback

Feel free to open [issues](https://github.com/svrooij/azure-static-web-app-deploy-action/issues) or [pull requests](https://github.com/svrooij/azure-static-web-app-deploy-action/pulls) to improve this action!
