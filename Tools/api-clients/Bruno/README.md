# Getting Started With Bruno for SharePoint Embedded

This Bruno collection was exported from Bruno v2.1.0. Use this version or higher to import it.

## Import the collection

1. Download [`SharePoint Embedded.json`](./SharePoint%20Embedded.json) and, if needed, [`template.bruno_environment.json`](./template.bruno_environment.json).
2. In Bruno, select **Import Collection** > **File** and choose the downloaded `SharePoint Embedded.json`.

Import from **File**, not **URL**. Importing the raw GitHub URL can fail with "Unknown collection format".

## Configure the environment

Populate `template.bruno_environment.json` with your tenant and application details, or import the environment file exported by the SharePoint Embedded VS Code extension (**Setup Postman or Bruno collection** > **Export environment settings file**).

| Variable | Value |
| --- | --- |
| `GraphUrl` | `https://graph.microsoft.com`. Do not include `/v1.0` or `/beta`; each request adds its own version segment. |
| `CallbackUrl` | `https://oauth.pstmn.io/v1/callback`. This must exactly match a **Web** redirect URI on your app registration. |

The VS Code extension offers to add `https://oauth.pstmn.io/v1/callback` to your app registration when it exports the environment. If you configure the app yourself, add that URI under **Authentication** > **Web** in Microsoft Entra admin center.

## Sign in

The **Delegated**, **ContainerType** and **ContainerTypeRegistration** folders each request a token with different permissions, so Bruno signs in separately for each folder the first time you use it, and Microsoft Entra asks you to consent to each new permission once. `FileStorageContainerType.Manage.All` and `FileStorageContainerTypeReg.Manage.All` may require an administrator to consent.

Leave Bruno's **Use system browser for OAuth** preference off. Bruno's sign-in window then captures the redirect to `CallbackUrl`, including the consent prompt. This preference applies to all of Bruno, not just this collection.