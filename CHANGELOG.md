# Changelog

All notable releases of **XSift** are documented here.

## v1.0.73 — 2026-12-22

- **Bulletproof Bookmarks-to-Likes Handoff:** Verified in-page Likes tab switching on X History with pointer + mouse dispatch, added a hard-navigation fallback (`location.assign`) when X's in-page tab switch doesn't fire, required `findHistoryTab('likes')` to exist before attempting in-page switch, and reset Firefox background-tab wake between Step 1 and Step 2.
- **No Double Overlay on Collector Tab:** Removed `#xsift-job-toast-root` immediately when the collector HUD mounts so the floating background toast and collector HUD never stack.

## v1.0.71 / v1.0.72 — 2026-12-22

- **Reliable Bookmarks-to-Likes Handoff:** Prevented lazy-loaded tweet image height jitter from resetting idle detection and added a 1-time `SAVE_ITEMS` retry on transient MV3 service worker channel closes.
- **Firefox Background-Tab Hydration Fix:** Wakes Firefox background collector tabs briefly for 1 paint frame so X's React SPA hydrates automatically.

## v1.0.7 — 2026-12-20

- **Quiet Background Sync & On-Screen Progress Toast:** 1-Click Bookmarks & Likes collection runs in a quiet background tab with a live floating progress toast on your active screen.
- **Cross-Browser Instant Cloud Vault Sync (Chrome ↔ Firefox ↔ Mobile):** Added **Connect Existing Vault** and automatic 2-way Cloud Vault pull on Dashboard open.

## v1.0.6 — 2026-12-20

- **Fixed End-of-Bookmarks Auto-Scroll Loop (Firefox & Chrome):** Tracked high-water `maxScrollYReached` and `maxScrollHeightReached` and waited for smooth-scroll nudges to settle so reaching the bottom of Bookmarks/Likes stops cleanly (~9s idle threshold) and transitions straight to Likes instead of resetting on Firefox's slower smooth-scroll animation.
- **Expanded Core Regression Suite:** Upgraded to 70 automated checks including a live VM test for Firefox-style delayed smooth scroll + end-of-list termination and AMO guardrails.

## v1.0.5 — 2026-12-19

- **Polished Settings & Plan UI (Desktop + Mobile PWA):** Improved Settings spacing, typography, custom `18×18px` rounded-square checkboxes, aligned **Free vs Pro** comparison columns with purple crown **PRO** badge and Timeline View row, renamed primary backup CTA to **Imports & Backups**, and enforced strict `[hidden]` visibility rules.
- **Mobile PWA Timeline View & Native Touch Polish (`app.xsift.pro`):** Added a fixed `36×36px` icon-only **Cards | Timeline** switcher, `100dvh` / `interactive-widget=resizes-content` layout fixes, `16px` coarse-pointer inputs (preventing iOS zoom), and fine-pointer gated hover states.
- **Automated Core Regression Verification:** Added a 66-check syntax, CSP, DOM-binding, CSS-guardrail, and live VM smoke-test suite protecting 1-Click X `/i/history` collection, unfocused smooth auto-scroll, and real-time click auto-save.

## v1.0.1 — 2026-12-18

- **Reliable 1-Click Likes Transition on X History (`/i/history`):** Switch directly from Bookmarks to the **Likes** tab in-page without an unnecessary reload, paired with a reload-safe `tabs.onUpdated` handler, multi-step fallback timers (`2.5s`, `5.5s`, `9.5s`), and a bubbling click fallback so Step 2 (Likes) reliably starts and auto-scrolls.
- **Cleaner Local-Only Dashboard:** Removed the legacy GitHub Releases update banner and `api.github.com` host permission; Chrome Web Store and Firefox Add-ons handle extension updates automatically.

## v1.0.0 — 2026-12-17

- **Timeline View (Pro):** Browse saved posts chronologically grouped by **Tweet Date** with a sticky right-hand vertical date scrubber on desktop (collapsing to a compact `Jump date` picker on narrow/mobile screens) across both the extension and `app.xsift.pro`.
- **Single-Row Progressive-Blur Toolbar:** Consolidated Search, `All / Bookmarks / Likes` pills, a `Filters` popover (Status, Tag, Sort, active count badge, and 1-click Reset), View switcher, `+ Add`, and `Export` into one compact sticky toolbar backed by a smooth progressive blur.
- **X `History` (`/i/history`) 1-Click Collection Fixes:** Updated Bookmarks & Likes auto-collection for X's new unified `History` layout, navigating directly to `/i/history/likes`, improving unfocused/background scrolling & infinite-loader nudging, respecting the user's Quick Sync toggle in auto-catch-up, and adding an inline **Full Scan** action in the collector HUD.
- **Auto-Reserve Default for Pro & Batch Reserve:** Enabled **Auto-Reserve Links** by default for Pro/Trial users and added a cancellable **Batch Reserve Unreserved Tweets** tool (`Reserve Next 50` / `Reserve All` with live progress) in Settings.
- **Firefox MV3 Support:** Added Firefox Add-ons (AMO) compatibility, native DOM rendering in content script and popup, Firefox-safe background window handling, and AMO data collection consent declaration.

## v0.9.97 — 2026-12-17

- **Brand Capitalization (`XSift`):** Standardized brand display spelling to **XSift** across the extension (`manifest.json`, popup, dashboard, collector HUD, exports), companion PWA (`app.xsift.pro`), landing page (`xsift.pro`), and store listing copy while preserving existing storage keys and custom dashboard URLs.
- **Trial Banner Button Fix:** Sized the **Get Pro Lifetime ↗** and **Start Free Trial** buttons in **Settings → Plan & Trial** to their content so labels stay cleanly on one line with zero clipping.
- **License Verification Hardening:** Replaced the legacy short checksum format on the backend API with high-entropy secret founder keys alongside Polar.sh validation.

## v0.9.96 — 2026-12-15

- **Brand Rename (`PostTuck` → `XSift`):** Rebranded the extension, Mobile & Web PWA, and store listing copy to **XSift**.
- **Mobile PWA Domain (`app.xsift.pro`):** Set `https://app.xsift.pro` as the default Mobile & Web PWA destination after verifying live HTTPS and QR setup; automatically migrates only previous default URLs (`x-bookmark-vault.pages.dev`, `post-tuck.pages.dev`) while preserving user-configured custom dashboard URLs.
- **Safe Transition & Compatibility:** Preserved the extension ID, all local storage/IndexedDB keys, and the existing Cloud Vault API endpoint.

## v0.9.95 — 2026-12-12

- **Mobile Domain Migration:** Set `post-tuck.pages.dev` as the default Mobile & Web PWA destination for setup links, QR codes, and new installations.
- **Existing Settings Migration:** Automatically update only the previous default PWA URL; preserve user-configured custom dashboard domains.
- **Version Visibility:** Display the running extension version beside the logo in the popup and dashboard using the manifest version.
- **Mobile QR UX:** Show full-width setup QR codes directly beneath the Instant Cloud Vault controls, consolidate link copying into one **Copy Setup Link** action, and toggle the QR without triggering a sync.
- **Cloud Sync Controls:** Rename the disable action to **Disable Cloud Sync** and clarify that disabling sync does not delete local links or the cloud vault.

## v0.9.9 — 2026-12-12

- **Settings & Import UX:** Redesigned the Settings modal with grouped navigation, inline Import Links & Backups, unified JSON backup importing, and improved panel padding.
- **Dashboard Filters:** Removed redundant sidebar quick categories and top account filter; added live All, Bookmarks, and Likes counts.
- **Card Layout & Reserve Status:** Added Reserved / Not reserved status badges, improved quote deduplication and two-line clamping, and measured Grid/Masonry column switching.
- **Plan & Trial UI:** Added plan comparison cards, trial upgrade action, and refreshed checkout links immediately after trial activation.
- **Extension Badge:** Removed the numeric action badge and restored the clean extension icon.

## v0.9.8 — 2026-12-12

- **Free Default Plan:** New installations now start on the Free plan. Pro features remain available through the free trial or a valid Pro license key.

## v0.9.7 — 2026-12-11

- **Public Update Checker:** The optional dashboard update checker now reads releases from the public version-history repository.

## v0.9.6 — 2026-12-11

- **Inline Import in Settings:** Import links and backups directly from the Backup & Local Data settings section without opening a nested modal.
- **Sticky Search on Desktop and Mobile:** Keep search and collection actions available while scrolling saved posts.
- **Fixes & Polish:** Matched the sticky search background transparency and blur to the filter bar and removed the MV3 badge from dashboard branding.

## v0.9.5 — 2026-12-08

- **2-Column Settings Modal:** Converted desktop Settings into a fixed-height modal overlay with a left category sidebar, live search bar, and recessed content pane.
- **Reserve Links (Link & Thread Preservation):** Automatically captures quoted posts and self-threads on X, resolves external link titles/descriptions/redirects, and attaches `web.archive.org` Wayback fallback links.
- **Auto-Tagging & Smart Search:** Built-in zero-key smart taxonomy (`Suggest Tags`, 1-click bulk `Auto-Tag`) and `Smart` concept-expanded search supporting inline filters (`is:reserved`, `has:video`, `tag:`, `from:`).
- **Free Trial & Pro Licensing:** Added 14-day Free Trial, lifetime license verification, 2-account Free limit, `Plan & Trial` settings tab, and upgrade prompt modal.
- **Universal Import & Live Sync Status:** Support for HTML/CSV/Markdown/JSON imports and real-time sidebar sync counts.

## v0.9.0 — 2026-12-07

- **Instant Cloud Vault (Zero Setup):** 1-click end-to-end encrypted sync (`AES-256-GCM`) with an offline QR code (`#v=...&k=...`) so your decryption key never leaves your devices.
- **Mobile-First PWA:** Bottom tab navigation, bottom-sheet filter overlay, horizontally scrollable bulk action bar, and iOS Safari Add-to-Home-Screen hash preservation.
- **Obsidian Desktop Dashboard & 3-Zone Popup:** Redesigned popup and desktop dashboard with 2-mode collapsible sidebar, Command Palette (`Ctrl+K`), Media Lightbox, and Grid / Masonry / Table views.
- **Built-In Update Checker:** 12-hour cached check against GitHub Releases notifies unpacked extension users when a newer version is published.
