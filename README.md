<img src="bugtrace.png" width="80" alt="">

# BugTrace for Chrome

Capture the steps, API traffic and console errors behind a QA failure, even when the test data can only be used once.

**[Download the Chrome extension v0.1.1](https://github.com/Omar-ibrahiim/BugTrace-AI-Releases/releases/download/v0.1.1/BugTrace-extension-v0.1.1.zip)** · [All releases](https://github.com/Omar-ibrahiim/BugTrace-AI-Releases/releases)

## Install

1. Download **BugTrace-extension-v0.1.1.zip** from the release assets. The automatic source archives contain this guide and the logo.
2. Extract the ZIP into a folder you can keep. No build tools are required.
3. In Chrome 118 or later, open `chrome://extensions` and enable **Developer mode**.
4. Click **Load unpacked** and select the folder containing `manifest.json`.
5. Pin **BugTrace** from the Extensions menu.

## Record a test

1. Open an authorized HTTP or HTTPS test page with fictional data. Close DevTools.
2. Choose **Start recording**. Leave the Chrome debugger notification active while you reproduce the problem.
3. Reopen the extension on the same tab and select **Capture defect**.
4. Review the steps, then choose **Copy steps** or **Save HTML**. Open an API row in the timeline to compare the request and response.

The log retains up to 1,500 events over five minutes. Network evidence covers same-origin Fetch and XHR calls. Changing origins ends the session.

## Before sharing

Use synthetic accounts only. Screenshots and optional silent tab videos can include everything visible in the tab. Review them before saving. Test mode requires an instrumented test page and can include unmasked fictional values in copied steps and HTML reports. Never use real credentials or personal data. Keep test evidence out of this public repository.

## Verify the download

SHA-256 for BugTrace-extension-v0.1.1.zip

`13d7c8b2e6ec84ba62d866ce962300f80021786073634f22609904f1c1e04ea7`