# Automation Control (ACFN) architecture

**Version 1.0.0**

## How the product fits together

| Layer | What it does |
| --- | --- |
| Web, Windows and Android | Provide access to the workspace, chat and product tools. |
| Agent workspace | TiTil coordinates work with Knowledge, Sales, Support, Platform, Finance, Marketing and Designer. Agents work within the permissions assigned to the workspace and feature. |
| Business data | The workspace combines business information, a website, a catalog and connected channels. Connections to read data are distinct from permission to reply or publish. |
| Content and delivery | The studio is used to prepare and review content. Publishing uses authorized channels. Heavy media processing is assigned to configured provider APIs or the user's device rather than the hosted control server. |

## Connection boundaries

- Website registration and public SEO analysis read accessible HTTPS content. Store configuration is separate and requires verification of the exact store domain. Monthly SEO page allowances apply across the workspace, not per site.
- A public social link is not an authorized account connection. Each supported operation still depends on the platform, account permissions and workspace controls.
- Google sign-in and Google Drive are separate. Preparing a draft or preview does not publish it, and a merchant payment connection is separate from an ACFN subscription.

## What's in this repository

- Multilingual product documentation and the [license](LICENSE).
- `assets/` for documentation images and `downloads/` for files and their recorded checksums.
- `scripts/`, `install.ps1` and `install.sh` for setup helpers; the included integration code is separate from the hosted control plane.

The hosted control plane and billing implementation are not part of this repository. Public visibility does not grant a license to modify or redistribute the product.
