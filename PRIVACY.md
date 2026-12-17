# XSift Privacy Policy

**Effective date:** December 10, 2026

XSift is a Chrome and Firefox extension for saving, organizing, searching, exporting, and optionally syncing X (formerly Twitter) Likes and Bookmarks. This policy describes how the extension handles information when you use it.

## Information stored by the extension

By default, XSift stores your saved links, post metadata, settings, sync state, and import/export data in your browser's extension storage on your device. This information is not sent to the XSift developer by default.

The extension may also store credentials or configuration that you provide for optional features, including:

- Your Instant Cloud Vault identifier and locally generated vault key.
- Your Google Apps Script Web App URL and secret.
- An optional Pro license key.

You can remove locally stored XSift data from the dashboard's settings or by removing the extension. Removing the extension may not remove all browser extension storage immediately; use your browser's extension data controls if necessary.

## Optional network features

XSift only uses the following network services when the corresponding feature is used:

- **X and Twitter:** The extension reads pages you visit on `x.com` or `twitter.com` to detect and save Likes, Bookmarks, and post information. It may request public post media metadata from X's syndication service.
- **Instant Cloud Vault:** Before vault data is uploaded, XSift encrypts the payload in the browser using AES-256-GCM. The cloud relay receives the encrypted payload and technical request metadata, but the vault decryption key is kept in the URL fragment and is not sent to the relay.
- **Link preservation:** If you enable Reserve Links, selected post and external URLs are sent to the configured XSift Cloud Worker to retrieve link metadata, article text, redirects, or archive information.
- **Google Sheets:** If you configure Google Sheets sync, XSift sends and reads your selected data through the Google Apps Script Web App URL that you provide. That Web App and Google Drive are controlled by you and are subject to Google's policies and your Apps Script configuration.
- **License verification and checkout:** If you activate Pro, the license key is sent to the XSift licensing service for verification. If you choose to purchase Pro, checkout is provided by the configured payment provider and is subject to that provider's policies.
- **Update checking:** The dashboard may check the GitHub Releases API for the latest published release. GitHub receives the request and standard technical metadata.

XSift does not use the saved data for advertising, does not sell it, and does not include an analytics or advertising SDK.

## Permissions

The extension requests permissions needed to:

- Store the vault locally and support large local collections.
- Inspect the active X tab and communicate with X tabs.
- Open background tabs for collection and enrichment workflows.
- Fetch the optional X, Google Apps Script, cloud relay, licensing, and update-check services described above.

The extension does not request passwords, cookies, browsing history, or access to unrelated websites.

## Data retention and deletion

Local data remains on your device until you delete it or remove the extension. Cloud Vault and Google Sheets data remain under the controls of the configured service and your account or vault credentials. Delete cloud data using the XSift dashboard controls and delete Google Sheets data from your Sheet. License-service records are handled by the service provider according to its retention practices.

## Security

XSift uses browser storage controls and client-side encryption for Instant Cloud Vault payloads. No software can guarantee absolute security, so protect your browser profile, vault URL, vault key, Google Apps Script secret, and license key.

## Changes to this policy

This policy may be updated when XSift's data handling or optional services change. The effective date above will be updated with material revisions.

## Contact

For privacy questions or requests, open an issue in the [XSift GitHub repository](https://github.com/adeprnm/xsift-versions/issues) without including private vault data, license keys, or Google secrets.
