# Auto Close Confirmation Tabs

[![GitHub release](https://img.shields.io/github/v/release/hmamoun/auto-close-confirmation-tabs)](https://github.com/hmamoun/auto-close-confirmation-tabs/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Tests](https://github.com/hmamoun/auto-close-confirmation-tabs/actions/workflows/test.yml/badge.svg)](https://github.com/hmamoun/auto-close-confirmation-tabs/actions/workflows/test.yml)

**[Website](https://hmamoun.github.io/auto-close-confirmation-tabs/)** |
[Privacy](PRIVACY.md) |
[Support](SUPPORT.md) |
[Changelog](CHANGELOG.md)

Chrome extension that automatically closes an HTTPS authentication tab after configured confirmation text appears and a countdown finishes.

## Download

Chrome Web Store publication is in progress. Until it is published, install the latest [GitHub release](https://github.com/hmamoun/auto-close-confirmation-tabs/releases) as an unpacked extension.

## Configure

1. Install the extension and open its options.
2. Add a rule by entering the exact hostname (without `https://`, a path, or a wildcard) and the confirmation text.
3. Choose a delay from 3 to 20 seconds and save the rule. Chrome asks for access to that HTTPS hostname.
4. Add as many rules as needed. Edit or remove individual rules from the list.

Alternatively, select confirmation text on an open HTTPS page. In the options, click **Load open tabs**, choose a sort mode for page title or position from the current tab, select that tab, and click **Use tab and selected text**. Review the populated form and save it. Chrome asks for temporary access to tab titles and URLs to list the tabs, and site access to read the selected text. If that hostname has no saved rule, site access is revoked after reading the selection and requested again when saving.

After saving, open or refresh the authentication tab. The extension watches for the text for up to 60 seconds after the page loads. When the text appears, the page displays the countdown before it closes. If several rules match the same page, the first saved matching rule determines the delay. Removing the last rule for a hostname revokes its site access.

An existing single-host configuration is migrated to a rule with a 3-second delay. Legacy settings with an invalid hostname or empty text are ignored rather than migrated.

## Behavior notes

- **Site access is required per rule.** If Chrome no longer grants access to a rule's hostname (for example, it was revoked in Chrome's extension settings), that rule is inactive and the options page reports it. Edit and save the rule to grant access again.
- **Failed closes are retried.** If the close request cannot be sent, the extension resumes watching the page instead of giving up. A page restored from Chrome's back/forward cache is also watched again.
- **Closing is re-checked.** If the confirmation text disappears during the countdown, the tab is not closed and the page keeps being watched.
- **Updates are safe.** When rules change, the registered content script is updated in place, so a failed update keeps the previous working configuration.

## How it works

- `options.html` and `options.js` manage rules and optionally read selected text from a chosen tab.
- `background.js` registers a content script only for configured hostnames and closes the matching tab.
- `content.js` checks visible page text locally, shows the countdown, and sends only an internal close request.
- `PRIVACY.md` explains the extension's data handling.

## Load unpacked for testing

1. Open `chrome://extensions`.
2. Turn on **Developer mode**.
3. Click **Load unpacked** and select this repository folder.
4. Open the extension's details, then **Extension options**, to configure it.

Run the automated checks with `node --test tests/extension.test.js` (Node.js 22 or later). The same command runs in GitHub Actions on pushes to `main` and on pull requests.

## Chrome Web Store submission checklist

- Suggested single-purpose statement: “Close configured HTTPS authentication tabs after their confirmation text appears.”
- Suggested listing description: “Automatically close browser authentication tabs after a confirmation message and a countdown. Configure hostnames, text, and delays, or select text from an open tab. Site access is requested only for chosen hostnames; page text is checked locally and is not sent to the developer or third parties.”
- Create the listing in the Chrome Web Store Developer Dashboard and fill out the single-purpose, privacy, and data-use disclosures accurately.
- After publishing this repository publicly, use `https://github.com/hmamoun/auto-close-confirmation-tabs/blob/main/PRIVACY.md` in the privacy-policy field.
- Use the 1280×800 screenshots and 440×280/1400×560 promotional assets in [store-listing/png](store-listing/png).
- Provide a support URL: https://github.com/hmamoun/auto-close-confirmation-tabs/blob/main/SUPPORT.md
- Test the packaged extension in Chrome, then upload a ZIP with `manifest.json` and the extension files at its root.
- Explain the `scripting` and `storage` permissions, optional temporary `tabs` access for the tab picker, and site access requested only for chosen hostnames. Ready-to-paste justifications, including for the broad `https://*/*` optional host permission, are in [store-listing/permission-justifications.md](store-listing/permission-justifications.md).
