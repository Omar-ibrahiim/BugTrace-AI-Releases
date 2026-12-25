# BugTrace AI for Chrome

Capture the steps, API traffic and console errors behind a QA failure, even when the test data can only be used once.

**[Download the Chrome extension v0.1.0](https://github.com/Omar-ibrahiim/BugTrace-AI-Releases/releases/download/v0.1.0/BugTrace-AI-extension-v0.1.0.zip)** · [All releases](https://github.com/Omar-ibrahiim/BugTrace-AI-Releases/releases)

## Install

1. Download **BugTrace-AI-extension-v0.1.0.zip** from the release assets. The automatic source archives contain only this guide.
2. Extract the ZIP into a folder you can keep. No build tools are required.
3. In Chrome 118 or later, open `chrome://extensions` and enable **Developer mode**.
4. Click **Load unpacked** and select the folder containing `manifest.json`.
5. Pin **BugTrace AI** from the Extensions menu.

## Record a test

1. Open an authorized HTTP or HTTPS test page with fictional data. Close DevTools.
2. Choose **Start recording**. Leave the Chrome debugger notification active while you reproduce the problem.
3. Reopen the extension on the same tab and select **Capture defect**.
4. Review the steps, then choose **Copy steps** or **Save HTML**. Open an API row in the timeline to compare the request and response.

The log retains up to 1,500 events over five minutes. Network evidence covers same-origin Fetch and XHR calls. Changing origins ends the session.

## Before sharing

Use synthetic accounts only. Screenshots and optional silent tab videos can include everything visible in the tab. Review them before saving. Test mode requires an instrumented test page and can include unmasked fictional values in copied steps and HTML reports. Never use real credentials or personal data. Keep test evidence out of this public repository.

## Verify the download

SHA-256 for BugTrace-AI-extension-v0.1.0.zip

`707c95a92a85490cfa4844735828163f80a34bdbf514ace8f468209377e85d84`