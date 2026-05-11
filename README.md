# Privacy Policy — Reddit Prospector

**Effective date:** 11 May 2026
**Extension:** Reddit Prospector (Chrome Web Store)
**Contact:** aashish.m@zohocorp.com

---

## TL;DR

Reddit Prospector is a fully local browser extension. It does **not** send
your data anywhere, does **not** track you, does **not** require an
account, and does **not** read any website other than `reddit.com`. All
captured posts and comments stay in your browser's local storage on your
device until you clear them or uninstall the extension.

---

## 1. What data the extension handles

Reddit Prospector only handles two kinds of information, and only locally:

### 1.1 Reddit content you choose to capture

When you turn the capture toggle on, the extension reads the following
**publicly visible** fields from the Reddit page you are looking at:

- Post or comment title / body text
- Author username (as already displayed by Reddit)
- Subreddit name
- Score (upvotes)
- Comment count
- Permalink URL
- Post or comment ID (Reddit's stable identifier, used for deduplication)
- Created timestamp

This is the same information that is already visible to any logged-in or
logged-out visitor of that Reddit page. The extension does **not** access
private messages, drafts, account settings, email addresses, or any
information behind a Reddit login wall that you cannot already see in the
browser.

### 1.2 Your settings

The extension stores your own configuration locally:

- Whether capture is enabled
- Capture mode (`all` or `keyword`)
- Your keyword list
- Your sentiment-analysis keyword dictionaries (positive / negative)
- Whether sentiment analysis is enabled

---

## 2. Where the data lives

All of the data above is written to **`chrome.storage.local`**, which is
storage that lives **on your device, inside your browser profile**. It is
**not synced** to any Google account, not synced to any cloud, and not
transmitted to any server.

The extension does **not** operate any backend, server, or database. The
developer cannot see, retrieve, or restore your data — only you can,
through your own browser.

---

## 3. What we do NOT do

We want to be explicit, because most extensions in this category collect
far more than they need:

- ❌ We do **NOT** transmit your captured data to any server.
- ❌ We do **NOT** include analytics, telemetry, or crash reporting.
- ❌ We do **NOT** include advertising or third-party ad SDKs.
- ❌ We do **NOT** read or modify any website other than `reddit.com`.
- ❌ We do **NOT** collect your name, email, phone number, address, IP
  address, location, browsing history, search history, or any other
  personally identifiable information (PII).
- ❌ We do **NOT** sell, rent, share, license, or transfer any user data
  to any third party — there is no data to transfer.
- ❌ We do **NOT** use your data for advertising, recommendation,
  profiling, or credit-scoring purposes.
- ❌ We do **NOT** use remote code, eval, or external script loading.
  Every line of code is bundled in the extension package and reviewed by
  Google during the Chrome Web Store review process.

---

## 4. Permissions explained

The extension requests the minimum permissions Chrome allows for its
functionality:

| Permission | Why it is needed |
|---|---|
| `storage` | To save your captured Reddit posts/comments and your settings in `chrome.storage.local`, on your device. |
| `activeTab` | To read the DOM of the Reddit tab you are currently viewing, so the extension can extract the post/comment data already on screen. |
| `scripting` | To inject the content script that parses Reddit's DOM. The script is scoped to Reddit only. |
| `host_permissions: *://*.reddit.com/*` | Restricts the content script to Reddit. The extension cannot read or modify any other website. |

The extension does **not** request `<all_urls>`, "read and change all your
data on all websites", access to your tabs, history, downloads, cookies,
clipboard write/read, geolocation, or any other broad permission.

---

## 5. Clipboard

When you click "Copy All", the extension writes the captured rows to your
**system clipboard** using the standard browser clipboard API. This is an
action you explicitly initiate. The extension never reads from your
clipboard.

---

## 6. Cookies and tracking technologies

The extension does **not** set cookies, does **not** use local storage on
any website, does **not** use IndexedDB, does **not** use service worker
caches for tracking, and does **not** include any tracking pixels,
fingerprinting libraries, or session replay tools.

---

## 7. Children

Reddit Prospector is not designed for or directed at children under 13.
We do not knowingly collect personal information from children. The
extension does not collect personal information from anyone of any age.

---

## 8. Data retention and deletion

You can delete every byte of data the extension has saved at any time, in
two ways:

1. Click **"Clear All"** in the extension popup.
2. **Uninstall the extension.** Chrome automatically wipes
   `chrome.storage.local` for an uninstalled extension.

There is no remote copy of your data, so once you clear it, it is gone.

---

## 9. Third-party services

The extension does not integrate with any third-party service, SDK, API,
or analytics provider. The only network requests made while the extension
is active are the requests Reddit itself makes — the extension does not
add any of its own.

---

## 10. Security

Because the extension does not transmit data, there is no transmission
channel to compromise and no server-side database to breach. The
extension code is delivered through the official Chrome Web Store and is
reviewed by Google before each release.

---

## 11. Your rights (GDPR / CCPA)

Because Reddit Prospector does not collect personal data and does not
operate a backend, there is **no data of yours that we hold** that you
could request access to, rectify, port, restrict, or delete from a
server. Your locally stored capture history is under your direct control
in your browser at all times, and you can wipe it with one click as
described in section 8.

If you have any questions about this, contact us using the address in
section 13.

---

## 12. Changes to this policy

If the extension's data practices ever change — for example, if a future
optional cloud-sync feature is added — this privacy policy will be
updated and the "Effective date" at the top will be revised. Material
changes will be announced in the extension's release notes on the Chrome
Web Store. Continued use after a material change indicates acceptance of
the updated policy.

---

## 13. Contact

Questions, concerns, or data requests:

**Email:** aashish.m@zohocorp.com

---

*Reddit, the Reddit logo, and related marks are trademarks of Reddit,
Inc. Reddit Prospector is an independent project and is not affiliated
with, endorsed by, or sponsored by Reddit, Inc.*
