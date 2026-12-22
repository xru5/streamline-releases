# Streamline for Windows

Plan a stream, save ideas and share a monthly calendar in your viewers’ time zones. Each creator gets their own schedule and publishes their own Netlify site.

[Download the Windows installer](https://github.com/xru5/streamline-releases/releases/latest/download/Streamline-Setup.exe) · [All releases](https://github.com/xru5/streamline-releases/releases)

## Install

Run Streamline-Setup.exe on an x64 Windows 10 or 11 PC and choose **Install and open**. The app includes its .NET runtime and uses [Microsoft Edge WebView2](https://developer.microsoft.com/microsoft-edge/webview2/). It installs under your Windows profile and adds a desktop shortcut.

The installer has no Windows publisher certificate. The app verifies subsequent updates with a separate signed manifest. Check the installer SHA-256 against the release notes before running it.

## Publish your calendar

1. Open **Viewer website** in the planner. Enter your channel name and an optional HTTPS stream link, then select **Publish details**.
2. Open **Netlify guide & export** and click **Export Netlify folder**. Explorer selects a folder in Documents containing only your public calendar page.
3. Sign in to your own [Netlify Drop](https://app.netlify.com/drop) account and drag the entire exported folder into the drop area. Share the resulting link. You can save the URL in Streamline for quick access.
4. Click a calendar day in the planner. Choose Stream, TBD, No stream or Day off. Save privately or review the public title, time and message before publishing.

Published dates sync automatically. Open calendars check for updates every 30 seconds. The planner can stay closed. When a new app version arrives, export the updated folder and upload it to your **existing** Netlify project under Deploys to keep the same URL. [Netlify’s upload guide](https://docs.netlify.com/deploy/create-deploys/)

## Data and updates

The public calendar reads from a separate Streamline schedule service. Anyone with the public site or feed URL can see published dates, messages and channel details. That includes past dates until you unpublish them. The service operator can access published data. Netlify hosts the page on your own account.

Private drafts and ideas are stored on this PC. A Windows-protected local publishing key identifies your creator feed. Keep the same Windows profile and keep your data folder private. Losing the key means losing editing access to the old feed. Fresh installs on a different computer create a separate feed. To remove a published entry, use **Unpublish** before retiring a calendar. Removing the Netlify page alone leaves the feed intact.

On launch, Streamline checks this repository for a newer release. A valid signature and matching installer digest are required before the app installs an update on close. You can also use **Viewer website → Check for updates**. This repository distributes Windows releases and documentation.

