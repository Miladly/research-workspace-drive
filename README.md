# Research Workspace Drive

A personal, non-commercial Google Drive integration for synchronizing research files using [rclone](https://rclone.org/drive/).

This public repository hosts **only the informational website and privacy policy** used for the Google OAuth application. It must never contain research data, OAuth credentials, client secrets, access tokens, or server configuration.

- Application home: https://miladly.github.io/research-workspace-drive/
- Privacy policy: https://miladly.github.io/research-workspace-drive/privacy.html

## Deploying the site

On GitHub, visit **Settings → Pages**, choose **Deploy from a branch**, select **main** and **/(root)**, then save. After deployment, verify both URLs before supplying them in the Google Cloud OAuth branding settings.

## Scope

The owner uses Google Drive read/write permission to read existing research folders and upload selected research artifacts. Authorization is granted through Google OAuth; files and tokens are handled locally by rclone, not by this static website.
