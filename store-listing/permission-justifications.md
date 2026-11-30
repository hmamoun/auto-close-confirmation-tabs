# Chrome Web Store permission justifications

**Single purpose:** Close configured HTTPS authentication tabs after their confirmation text appears.

## `optional_host_permissions`: `https://*/*`

The extension cannot know in advance which authentication pages a user needs to close, so the
manifest must declare the full HTTPS pattern as *optional*. It is never granted at install time.
Chrome's `permissions.request` only accepts origins that fall inside this declared optional
pattern, so no narrower declaration is possible.

At runtime the extension requests access one exact hostname at a time (`https://<host>/*`), only
when the user saves a rule or uses the open-tab picker for that host. Access is revoked when the
last rule for the host is removed, and after the tab picker reads a selection for a host with no
saved rule. The extension never requests wildcard subdomains or the entire `https://*/*` pattern.

## `scripting`

Registers the content script only for the hostnames the user has configured and granted, and reads
the user's selected text from a chosen tab in the open-tab picker.

## `storage`

Stores the user's rules (hostname, confirmation text, delay) locally in `chrome.storage.local`.

## Optional `tabs`

Requested temporarily when the user clicks **Load open tabs**, to list tab titles and URLs. It is
revoked as soon as the list is loaded.

## Remote code

None. All code ships in the extension package.
