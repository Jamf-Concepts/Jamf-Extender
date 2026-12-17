<p align="center">
  <img src="assets/icon.png" alt="Jamf Extender" width="128">
</p>

# Jamf Extender

A Chrome extension that enhances the Jamf Pro web interface with inline smart group membership, configuration profile deployment status, policy scope details, and smart group usage data without navigating away from the page.

[Install for Safari from Mac App Store](https://apps.apple.com/us/app/jamf-extender/id6761075435?mt=12)

[Install for Firefox from Firefox Browser Add-ons](https://addons.mozilla.org/en-US/firefox/addon/jamf-extender/)

[Install for Chrome and Edge from Chrome Web Store](https://chromewebstore.google.com/detail/jamf-extender/gjgdljckajmddkbcodiaimlfhjalfdnk) (For Edge, enable "Allow extensions from other stores" then navigate to this link.)

## How to configure

Most features work as soon as you are signed in to Jamf Pro — read features use your active sign-in session, so no setup is required. Configure an API client only if you want the write actions (**+ Add Category**, deleting unused packages, saving roles from the API Role Privilege Picker) or want cross-product panels.

### Jamf Pro (Quick Setup)

1. Sign in to your Jamf Pro instance (`*.jamfcloud.com`).
2. Click the **Jamf Extender** icon in your browser toolbar.
3. Click **Quick Setup**. The extension creates an API role and API client for you and stores the credentials per instance (in the macOS Keychain when the Safari app is installed).

The status pill next to the Jamf logo shows the result: **Extension Active** (green) means you're done; **Configure Extension** (yellow) means the instance has no credentials yet.

Self-hosted or custom domain? Open the popup on your Jamf Pro page, click **Grant Access to Jamf Extender on This Site**, approve the prompt, re-open the popup, click **Add as Jamf Pro Instance**, then run Quick Setup. Prefer to create the API client yourself? See [Manual Setup](#manual-setup).

### Jamf Security Cloud

1. Sign in at `radar.wandera.com` on a page whose URL contains a `customerId`.
2. Open the Jamf Extender popup, find the **Jamf Security Cloud** section, and click **Set Up Automatically** (optionally rename the key first).
3. Copy the Client ID and Client Secret when they appear — they are shown only once. On Safari and Firefox, keep the Security Cloud tab open while setup runs.

### Jamf Protect

1. Sign in to your Protect instance (for example `overview.protect.jamfcloud.com`).
2. Open the Jamf Extender popup, find the **Jamf Protect** section, and click **Set Up Automatically**.
3. Copy the Client ID and password when they appear — they are shown only once.

### Link products with Portal Groups

To see Security Cloud and Protect panels on Jamf Pro device pages, add a portal group: open the popup, go to **Portal Groups**, name the group, pick the Jamf Pro instance, pick a Security Cloud customer ID and/or Protect instance, and click **Add Group**. See [Portal Groups Setup](#portal-groups-setup).

### Apple School Manager / Apple Business Manager

No configuration is needed. Sign in to `school.apple.com` or `business.apple.com`; the tools use your live session. Turn them off with the **ASM / ABM extender** preference.

### Preferences

Open **Preferences** in the popup or the **Jamf Extender** sidebar panel to adjust nav bar color and labels, shimmer underlines, auto-scan, and panel toggles. Use **Export / Import Preferences** to copy your settings to another browser (credentials are never included).

## What's new in 1.3.7

- **Extender panel in the sidebar of every console** — Jamf Protect, Jamf Security Cloud (RADAR) and Jamf Manager for Android now get the same "Extender" flyout settings panel as Jamf Pro, replacing the floating status pill on those consoles. The button sits in each portal's own left navigation ("Protect Extender" / "Security Cloud Extender") and the panel is portal-aware: the credentials for the console you're on are front-and-center, Jamf-Pro-only tools stay out of the way, and the status-pill toggle in Preferences brings the old pill back if you prefer it.
- **ASM / ABM: Unlimited app licenses** — Apple now gives free apps an unlimited license count, reported as 2,147,483,647. The Location / Org Unit Apps and Books list shows **Unlimited** for those titles instead of the raw number, and the summary counts them separately (for example "120 + 3 unlimited titles").
- **Jamf Security Cloud setup works on Safari and Firefox** — **Set Up Automatically** in the toolbar popup no longer fails with "XSRF-TOKEN cookie not found" on Safari (and Firefox); when the extension can't use the portal session directly, the key and local-admin setup now run from the open Jamf Security Cloud tab (#41)
- **Jamf Security Cloud setup suggests the right admin email** — the local-admin email in the toolbar popup is now pre-filled only from the saved credentials of the customer in the open Jamf Security Cloud tab, never from another tenant's (MSPs with several customers saved) (#41)
- **Search result columns are remembered** — on computer and mobile device search results, reordered, hidden and added columns (including Extension Attributes) come back the next time results with the same displayed fields open, and removing the Management ID column sticks. **Reset columns** in the Columns picker restores the default layout (#54)
- **Search result column fixes** — Extension Attribute columns now fill in their values, a removed Extension Attribute column can be added again, and hidden added columns are left out of the CSV export
- **Straight to the inventory list** — Option-click (Alt-click) **Search inventory** under Computers or Devices in the side nav to open the full list of computers or mobile devices without stopping at the search form. Turn on the **Nav goes straight to inventory list** preference (popup + sidebar panel, default off) to make that the normal click; Option-click then opens the search form. Spotlight also lists **Computers — All Inventory** and **Devices — All Inventory** (#6)
- **Change Management Logs: Export CSV** — The filter bar has an Export CSV button that downloads the entries currently shown, so a filtered view can be analysed in a spreadsheet.
- **Packages: Scan Package Usage in Continuous view** — The scan button, Used column and delete now also work when your Table View Option preference is Continuous; the button sits above the table because that view has no pagination bar.
- **AI Visibility block buttons are back** — after a Jamf Account page update, **Configure Additional Blocks**, the per-product **Block {product}** links and the **Block Configured in Protect** pills had stopped appearing on the AI Visibility page. They show again.

- **Jamf Manager for Android**: Support for the new whitelabel console. The extension is now compatible with `*.manager-for-android.jamfcloud.com`.

### Developer mode

A hidden, session-only switch for features that are built but not yet public. Add `?developer=true` to the URL of any page Jamf Extender runs on and refresh — a **Developer** section appears in the Extender flyout and the toolbar popup with one toggle per pre-release feature (all off until you flip them) and an **Exit developer mode** button. It resets when you close the browser, is never saved to your preferences, and never appears in a preferences export.

### ASM / ABM extender is now public

The Apple School Manager / Apple Business Manager tools are shown by default — no developer mode needed. Use the **ASM / ABM extender** preference in the popup or the sidebar panel to turn them off or on; it applies immediately. Developer mode remains available for future pre-release features.

### ASM / ABM nav buttons are back to a plain gear icon

The Jamf Extender logo on the Location / Organizational Unit / Management Services nav buttons added more visual noise than clarity next to Apple's own nav icons, so it's reverted to a plain gear — same buttons, same panels, just a simpler glyph.

### AI Governance policy downloads work again

On Jamf Account's AI Governance → AI Policies page, **Download Policies for Windows** and the per-policy **Export for Windows** menu item work again after Jamf changed its AI Governance API. If a download still fails, the error now includes the server's explanation.

### Safari app now supports macOS Sequoia and later

The Safari app's minimum macOS version is now 15.0 (Sequoia), restoring an n-2 support window of macOS 27, 26, and 15.

## What's new in 1.3.1

### Reads now use your Jamf Pro sign-in

Every read feature — usage scans, group membership, scope popovers, search-result columns, application usage, inventory exports, the dashboard health pill — now runs on your **active Jamf Pro session** instead of the configured API client. As long as you have a Jamf Pro tab open and signed in, these features work with **no Quick Setup required** (the extension falls back to the API client only when no session has been captured). The API client is now needed only for the handful of **write** actions you trigger yourself: creating a category, deleting an unused package, and saving an API role from the Privilege Picker.

## What's new in 1.3.0

### Spotlight Command Palette (⌘K)

A macOS-Spotlight-style search palette for Jamf Pro. Press **⌘K** (Cmd+K or Ctrl+K) or click the new **magnifying-glass button** in the top nav bar — just to the left of the status pill — to open it. Instantly search across computers, mobile devices, users, policies, macOS + mobile configuration profiles, scripts, packages, smart/static groups, buildings, departments, categories, and sites, plus a full index of every Settings and navigation page. Narrow with scoped queries like `serial:C02XR1`, `id:512`, `policy:enroll`, `profile:wifi`, `os:15`, `app:Chrome`, or `settings:sso`, with fuzzy matching and full keyboard navigation (↑↓ to move, ↵ to open, ⌘↵ for a new tab, Esc to close). It reuses your existing Jamf Pro session — no second sign-in and no Quick Setup required — and every request is read-only. The same palette also works on **Jamf Protect** (navigation launcher + computer search) and **Jamf Security Cloud (RADAR)** (navigation launcher + device search), jumping to any console page by its real route and, on RADAR, finding devices by user name, email, or device type.

## What's new in 1.2.4

### Usage Telemetry

Jamf Extender now records interactions with its own UI — every button, toggle, dropdown option, and modal action — together with the Jamf Pro tenant ID (`/api/v1/m2m/tenant-id`), the feature/element, a label, the resulting value, the page context, and a timestamp. Events are buffered on-device in extension storage and mirrored to the service-worker console; nothing leaves the browser. Capture is automatic for every current and future Extender control, and a single delivery point makes adding an external collector later a one-line change.

### Attachment Scanner

The search query-type dropdown on the Computers and Mobile Devices search pages gets a new **Attachments** option. Pick it, choose an advanced search / smart group / static group, and the extension scans every device in that scope for uploaded attachments — then lists the devices that have any, with the device name (opens in a new tab), the attachment count, and each file's name + size. Computer attachments come from the Jamf Pro API (Read Computers); mobile attachments are read from the device record using your active Jamf Pro session, so no extra privileges are needed.

### Packages — Usage Scan, Delete Unused, Download

On Settings → Computer Management → Packages, a new **Scan Package Usage** button next to the pagination summary walks every policy and Computer PreStage Enrollment to find packages that aren't referenced anywhere. After the scan a new **Used** column appears to the left of the row-select checkboxes with green ✓ / red ✗ chips per row; hover the green ✓ for a popover listing the policies and prestages that use the package, click the red ✗ to delete it via the Pro API. The scan uses the captured Jamf Pro session token (no extra API privileges needed) so users without delete access can still see which packages are unused; only the delete action requires the new `Delete Packages` privilege on the role (auto-added by Quick Setup).

On an individual package's page a **Download** button now sits immediately to the left of **History**, matching the per-row Download button the list page already has. It's a clone of the page's own History button, so it looks and behaves like a native one in both themes. The extension resolves the package's file name and a short-lived presigned download URL in the background and hands it straight to the browser's download manager — the signed URL never reaches the page. It runs on your active Jamf Pro session (no Quick Setup needed), and only packages stored in the Jamf Cloud Distribution Service can be downloaded — the Jamf Pro API has no download path for a file-share distribution point, and that case gets a clear explanation instead of a silent failure.

### Instance Label (global)

A second, independent label pill that sits beside the per-origin **Nav Bar Label**. Flip the **Instance label** toggle in Preferences and every Jamf Pro instance you manage auto-populates with its hostname prefix (e.g. `overview.jamfcloud.com` → `overview`, `jamf.company.com` → `jamf`) — one global setting applied across every instance. Pick the pill's **background and text colors** with the global color pickers. Both labels can be shown at once so you can combine a stage name (PRODUCTION / STAGING) with the instance identifier.

### Extension Attributes in the search column picker

The Columns picker on computer and mobile-device search results now lists every enabled **Extension Attribute** defined in the instance as a dynamic **Extension Attributes** group. Add any EA as a column and its values stream in for the visible rows (multi-value EAs joined with `, `). Works on advanced and basic searches for both computers and mobile devices. Mobile instances that don't expose the dedicated EA-list API fall back to harvesting EA definitions from the first device's detail record.

### Column picker + CSV export on basic searches

Previously only Advanced Computer Searches and Advanced Mobile Device Searches got the **Columns** picker + **Export CSV** toolbar. Basic text searches (`?query=…&queryType=…`) now get the same treatment — add inventory fields and Extension Attribute columns, reorder, hide, and export, no saved advanced search required.

### Policy Risk Report — disabled bucket

Ongoing + Recurring Check-in policies that are currently **disabled** are now counted and displayed separately (neutral-gray `⊘ N disabled` pill) instead of being lumped in with the caution/warning buckets. Enabled policies that meet the risk criteria still show as caution or warning as before. Hover any pill for the per-policy list with direct links.

### Firefox multi-tab reliability

Fixed a boot-race bug where opening two Jamf Pro tabs in Firefox shortly after browser start would leave the second tab without the extension. The post-startup safety-net injection now stays armed for two minutes, covering every matching tab that loads during that window.

### Apple School / Business Manager — searchable picker and a logo button

The **Source Location / Organizational Unit** dropdown in the management panel used to stop at 200 entries with nothing to tell you the rest were missing. It now lists the whole tenant, and a **search box** above it finds one by name using the same server-side search Apple's own picker uses — so it stays fast no matter how many you have. Matches appear as a **clickable list right under the box**: click one (or arrow down and press Enter) and it's selected, no scrolling through the dropdown. Both dropdowns always keep the complete list, so searching never hides a choice. The buttons Jamf Extender adds to the ASM/ABM nav also show the **Jamf Extender icon** now instead of a generic gear, so it's obvious at a glance which controls are ours.

### Apple Business Manager — missing buttons restored

The Jamf Extender button next to ABM's **Management Services** nav entry never actually appeared: it was being appended to whichever copy of ABM's nav came first in the page, which is often the hidden responsive copy, and it was drawn as a text label that the nav's own clipping rules cut off. It is now the same button already used next to Organizational Units, it only ever attaches to the copy of the nav that's on screen, and it finds the entry by its visible name — so an Apple rename won't hide it again. The **⋯** button on individual MDM server rows, which had never rendered at all, now works too. Both open the MDM Server Management panel.

### API Role Privilege Picker — edit-mode improvements

When editing an existing API role, the picker now pre-ticks every privilege already on the role (by reading the Privileges combobox's selected-option chips — including across nested shadow roots — with a 10s retry loop for late-arriving chips). Saving via the picker's **Save Role** button now navigates back to the read-only view of the role instead of leaving the page stuck in edit mode.

## Features

### Spotlight Command Palette (⌘K)

- **Global search** — Press **⌘K** (Cmd+K / Ctrl+K) or click the magnifying-glass button in the nav bar (left of the status pill) to open a Spotlight-style command palette anywhere in Jamf Pro.
- **Search everything** — Live search across computers, mobile devices, users, policies, macOS + mobile configuration profiles, scripts, packages, computer/mobile groups, blueprints, compliance benchmarks, PreStage enrollments, buildings, departments, categories, and sites — plus a complete index of Settings and navigation destinations.
- **Scoped queries** — Narrow with a prefix: object types (`computer:`, `policy:`, `profile:`, `group:`), fields (`serial:`, `id:`, `name:`, `mac:`, `udid:`, `username:`), inventory metadata (`model:`, `os:`, `build:`, `asset:`, `user:`), "which Macs have this app" (`app:Chrome`), and navigation (`settings:`, `go:`).
- **Record-type filters** — A collapsible "Filter by type" section (starts collapsed) with checkbox pills limits which types are searched. Or type **`!`** for a suggestion dropdown (e.g. `!mob` highlights **Mobile Devices** — hit Enter to fill it in); the type locks into a chip while you keep typing, and backspace unlocks it.
- **Exact match** — Wrap the term in quotes (`"yuresko"`) to match that literal string only, skipping fuzzy matching.
- **Fuzzy + keyboard-first** — Fuzzy matching with highlighted hits, relevance-ranked groups, and full keyboard control (↑↓ / Home / End, ↵ to open, ⌘↵ for a new tab, Esc to close).
- **Uses your session** — Reuses your existing Jamf Pro sign-in (no second login, no Quick Setup needed); every request is read-only. Follows Jamf Pro's light/dark theme.
- **Works in Jamf Protect + Jamf Security Cloud too** — The same ⌘K palette + nav-bar button appears on Jamf Protect and Jamf Security Cloud (RADAR). Type a page name (Alerts, Plans, Analytics, Devices, Reports, Settings, sub-pages like Web Protection or Exceptions, …) and it jumps you there by the console's own real route. On **Jamf Protect** it also searches computers, and on **Jamf Security Cloud (RADAR)** it searches devices by user name, email, or device type — reusing your signed-in session, no API client or setup.
- **Toggle** — On by default; turn it on/off per browser with the **"Spotlight search (⌘K)"** preference in the popup and the sidebar panel.

### Smart Computer Groups

- **Device Table** — View all devices in a smart group directly on the detail page, with serial numbers and pagination
- **Hover Popovers** — Hover over group names or counts on the list page to preview device membership
- **"Where It's Used" Drawers** — See which policies, profiles, restricted software, Mac apps, patch policies, eBooks, app installers, webhooks, and blueprints target, limit, or exclude each smart group
- **Actions** — Convert unused smart groups to advanced computer searches, or delete them directly
- **Email Notification Indicator** — See which smart groups have "Notify on change" enabled
- **Nesting Detection** — Caution/warning badges for groups with nested "Computer Group" criteria

### Mobile Device Smart Groups

- **Device Table** — View mobile devices in a group on the detail page (name, serial, Wi-Fi MAC)
- **Hover Popovers** — Hover over group names/counts to preview mobile device membership
- **"Where It's Used" Drawers** — See which mobile config profiles, mobile device apps, eBooks, webhooks, and blueprints scope to each group
- **Actions** — Convert to advanced mobile device search, or delete directly
- **Email Notification Indicator** — See which mobile smart groups have notifications enabled
- **Nesting Detection** — Caution/warning badges for groups with nested "Mobile Device Group" criteria

### Configuration Profiles (macOS + iOS)

- **Payloads Drawer** — Click the "Payloads" button next to any profile name to expand an inline drawer showing all configured payloads (Wi-Fi, VPN, Restrictions, Certificates, SCEP, PPPC, etc.) with human-friendly labels and raw `PayloadType` identifiers
- **Compare Profiles** — Click the "Compare Profiles" button above the table to enter selection mode. Check 2 or more profiles and click "Compare" to see a side-by-side comparison modal showing each profile's scope summary and payload matrix. Shared payloads are highlighted green; unique payloads are easy to spot at a glance
- **Scope Hover Popovers** — Hover over the Scope column to see full scope details: targeted groups with device membership, individual devices, limitations, exclusions, and "All Computers"/"All Mobile Devices" flags
- **Deployment Status Popovers** — Hover over Completed/Pending/Failed cells to see deployment details with device names and serial numbers

### Policies

- **Scope Hover Popovers** — Hover over the Scope column on the policies list to see full scope details: targeted groups, individual computers, "All Computers" flag, limitations, and exclusions — all with clickable links
- **Policy Risk Report** — Scan bar above the policies table flags risky policies:
  - **Caution** — Ongoing frequency + Recurring Check-in trigger (scoped to specific groups/computers)
  - **Warning** — Ongoing frequency + Recurring Check-in trigger + All Computers scope
  - **Disabled** — Same risky configuration but currently disabled — shown as a neutral-gray pill separate from caution/warning so they don't inflate the risk counts
- **Package / Script / Printer Links + Copy Buttons** — On the policies list (expanded plan rows) and the policy view/edit page (payload panes and picker tables), package, script, and printer names become links to their detail page (new tab), each with **"Copy Name"** and **"Copy Link"** buttons to the right.

### Blueprints

- **Settings Hover Popover** — Hover over a blueprint name or "Open" button on the blueprints list page to see all configured settings (DDM profiles, passcode policies, software update settings, and more) with human-readable setting names and color-coded values.
- **Scope Hover Popover** — Hover over "Scoped to" on any blueprint card to see the resolved scope: targeted smart groups with device membership, computer names, and serial numbers. Includes an **Export CSV** button for full device-level scope reports.
- **Loading Indicator** — A small "Jamf Extender Loading…" pill beside the header buttons while data loads. It never covers a button; on narrow windows it shrinks to a compact circle (a red "!" if loading fails).

### Search Results — Column Picker + CSV Export

- **Extra Columns** — On advanced and basic computer and mobile device search results, a "Columns" button opens a picker grouped by API section (General / Hardware / User & Location / Purchasing / Security) so you can add serial number, management ID, OS version, username, purchase price, SIP status, and more as extra columns to the results table.
- **Management ID Column** — Shown by default on search results. Toggle it off with the "Management ID column (reports)" preference (popup + sidebar); it then stays in the "Columns" picker so you can still add it manually.
- **Extension Attributes** — The column picker also lists every enabled Extension Attribute defined in the instance, grouped under "Extension Attributes". Add any EA as a column and its values stream in for the visible results. Multi-value EAs are joined with `, `.
- **Reorder + Hide** — Drag column headers (or drag rows in the picker) to reorder. Uncheck any column to hide it from the table and the CSV export. Your layout is remembered for the next time results with the same displayed fields open; **Reset columns** in the picker restores the default.
- **Straight to the inventory list** — Option-click (Alt-click) **Search inventory** under Computers or Devices in the side nav to skip the search form and list every computer or mobile device. Turn on the "Nav goes straight to inventory list" preference (popup + sidebar) to make that the normal click; Option-click then opens the search form.
- **Export CSV** — One click downloads a CSV of the currently visible, ordered columns across all rows in the search.

### Licensed Software (Application Usage)

- **Application Usage Report** — On the Licensed Software list page (`licensedSoftware.html`), a panel above the table lets you select an Advanced Computer Search, pick a time range (1 day, 7 days, 30 days, 3 months, 1 year, or custom dates), and run an aggregated application usage report across all computers in that search. Results show each application's total foreground time, total opens, and number of distinct computers — sortable by any column and filterable by app name. The selected search is saved per Jamf Pro instance.
- **Unused App Search** — A second tab on the same panel. Enter an application name (case-insensitive partial match), select an Advanced Computer Search and time range, then click "Find Devices" to discover all computers that have NOT used that application in the specified period. Results show Computer Name (linked to device record), Serial Number, Username, Email, Model, and Computer ID with a summary count (e.g., "12 of 50 devices have not used Self Service in the last 30 days"). Export results as CSV (named after the search) via the "Export CSV" button. Save your search configuration (search + app name + time range) with "Save Search" and reload it later from the "Saved Searches" dropdown.

### Mobile Device Apps — XML Validator

- **Live Syntax Assistant** — On the mobile device app detail/edit page (`mobileDeviceApps.html?id={id}`), a validation panel appears below the AppConfig plist textarea. As you type, the assistant checks bracket/quote balance, malformed tags, unescaped `&` characters, tag matching, plist structure (key/value alternation in `<dict>`), leading/trailing whitespace in values, and empty/blank elements.
- **Line Number Gutter** — A line-number gutter is injected alongside the textarea for quick reference when issues point at specific lines.
- **Issue Cards** — Problems are listed with severity badges, line numbers, and suggested fixes. Runs entirely client-side — no credentials required.

### Change Management Logs

- **Advanced Filtering Bar** — On the Change Management Logs page, a filter bar is injected above the native table with free-text inputs for Username, Object Type, and Object Name, plus an Action dropdown. Filters apply live and combine with AND logic.
- **Row Counter + Clear** — A live count of matching rows updates as you type. A Clear button resets all filters in a single click.
- **Export CSV** — Downloads the entries currently shown (after filtering) as `change-management-log-YYYY-MM-DD.csv`, with the table's column headers. Values starting with `=`, `+`, `-` or `@` are prefixed with `'` so spreadsheets do not treat them as formulas.

### Source Link

- The popup footer and the sidebar panel footer both link to the project on GitHub (https://github.com/Jamf-Concepts/Jamf-Extender) and show the version you're running.

### Dashboard Request Acceptance

- **Inline Indicator** — On the Jamf Pro dashboard, a **"Request acceptance:"** figure appears next to the version string. Polls Jamf Pro's `GET /api/v1/health-status` endpoint and reads the `oneMinute` acceptance rate for each bucket (`api`, `ui`, `device`, …). Shows **"100%"** (every bucket admitted everything that arrived in the last minute), **"{N} at capacity"** (one or more buckets are at their throughput ceiling), or **"Unavailable"** / **"Unknown"** if the endpoint doesn't respond.
- **What "at capacity" means** — It is **not** an outage or a reduced level of service. The bucket is running at its full concurrent throughput and telling the overflow to retry shortly. For `device`, an acceptance rate below 100% means Jamf Pro is processing the maximum number of concurrent MDM commands it allows and is deferring the rest — every device still gets serviced, just not in that same minute.
- **Expandable Breakdown** — Click the chevron for a per-bucket list. Green at 100%, plain text while a bucket is merely at capacity, amber only below 75% acceptance, where sustained deferral is worth a look. Reflects Jamf Pro's own internal admission metrics — does not cover certificate expiry, disk space, backup state, APNs push latency, or patch feed freshness.
- **"What this means"** — A collapsible explainer at the bottom of the breakdown, for anyone reading the numbers for the first time: what an acceptance ratio is, why below 100% means full throughput rather than reduced service, and what that specifically means for `device` (Jamf Pro is already running the maximum number of concurrent MDM commands it allows and is asking the rest to come back later — not processing fewer devices). Quotes the endpoint's own API documentation: *"Retrieve request acceptance ratios for this Jamf Pro node."*
- **Toggle** — Show/hide via the **"Request acceptance (dashboard)"** toggle in Preferences (popup + sidebar). Defaults on; live, no reload.

### Jamf Security Cloud (Security Cloud)

- **Quick Setup** — Detects `radar.wandera.com` tabs and generates API client keys automatically using your active session cookies. Credentials are stored per customer ID to support multiple Security Cloud instances.
- **Status Pill** — The status pill on `radar.wandera.com` and `*.manager-for-android.jamfcloud.com` pages is replaced by the sidebar Extender panel (turn the **status pill** preference back on to restore the floating pill, which anchors next to the Jamf nav logo and shows configure/active state based on stored Security Cloud credentials for the current customer ID)
- **Portal Groups** — Link a Jamf Pro instance to a Security Cloud customer ID and/or a Jamf Protect origin (e.g., "Dev" = dev.jamfcloud.com + Security Cloud customer 12345 + overview.protect.jamfcloud.com). Configured in the extension popup under **Portal Groups**.
- **Panel Toggle** — The Security Cloud side panel on device detail pages can be hidden/shown via the "Security Cloud panel" toggle in Preferences. Defaults to on.
- **Security Cloud Device Lookup** — When viewing a mobile device in Jamf Pro (`mobileDevices.html?id={id}`), if a portal group exists for that instance, a "Security Cloud" toggle button appears next to the History button in the breadcrumb actions bar. Clicking it opens a collapsible panel below the breadcrumb bar showing risk category, status, enrollment, last connector update, last DNS traffic, and last private access DNS traffic. Data is fetched lazily on first open. The panel header links directly to the device in Security Cloud.
- **Vulnerability Management** — The Security Cloud side panel shows a "Vulnerabilities" section with per-software breakdown listing each app/OS with version, vulnerability count, and max severity badge. Each software entry shows its vulnerability count with an expandable drawer listing individual CVEs (severity badge, exploited flag, linked to NVD). The section title links to the vulnerability management page in Security Cloud. Available on both **computer** and **mobile device** detail pages.
- **App Risk Ratings** — On the mobile device apps list page (`mobileDeviceApps.html`), color-coded risk badges (HIGH/MEDIUM/LOW) appear inline next to each app name. Cross-references Jamf Pro app bundle IDs with Security Cloud app-insights data. Requires a Portal Group linking the Jamf Pro instance to a Security Cloud customer ID. Visibility is controlled by the **Security Cloud app risk** toggle in Preferences.
- **Deployment Column** — On the mobile device apps list page, a "Deployment" column appears right after "Source" showing each app's deployment method (Self Service vs Install Automatically). Loaded in one background request using your active session — no extra API privileges.

### Mobile App Security Report

- **Configure URL and Key** — Enter your mobile app security report gateway URL and API key in the Jamf Extender popup under **Mobile App Security Report**. The extension validates access with a pre-flight check before enabling features.
- **In-line Risk Scores** — On the mobile device apps list page (`mobileDeviceApps.html`), each app shows its security risk score, risk category, and recommendation from your app security provider. Data is fetched from the API Gateway URL you saved.
- **Detailed Findings + History** — Click on an app's risk score to see detailed security findings (latest snapshot) and a time-series history of risk assessments. Track how app security risk has evolved over time.
- **Manage Keys** — Replace the saved URL or key with **Update**, or delete any saved credential with **Remove** in settings.
- **Testing another gateway** — Save that gateway's URL in the same form.

### Add Category Inline

- **+ Add Category option** — pinned to the top of every category dropdown in Jamf Pro (Policies, Profiles, Apps, Patch Policies, Scripts, Packages, Restricted Software, eBooks). Selecting it opens a small modal that creates the category via `/api/v1/categories` and picks it in place — no need to navigate away. Requires the `Create Categories` privilege on the API role (auto-added by Quick Setup).

### Usage Telemetry

- **Self-UI interaction logging** — Records clicks and toggles on Jamf Extender's own injected controls (buttons, switches, dropdown options, modal actions), with the Jamf Pro tenant ID, feature/element id, label, action + value, page context, and timestamp.
- **On-device** — Buffered in extension storage (capped) and mirrored to the service-worker console as JSON; nothing is sent off-device. Press **Cmd/Ctrl + Shift + Y** on a Jamf Pro tab to download the buffer as `jex-telemetry.json`.
- **Tenant ID** — Resolved via `GET /api/v1/m2m/tenant-id` using your active Jamf Pro session (no API client); cached per instance.
- **Future-proof** — One prefix-delegated capture listener covers every control following the extension's naming convention, so new features are logged automatically; a single delivery function makes adding a remote collector later trivial.

### Attachment Scanner

- **"Attachments" query type** — The search query-type dropdown on the Computers search page and the Mobile Devices search page gains an "Attachments" option next to the built-in types.
- **Pick a scope, scan it** — Selecting it opens a modal where you choose an advanced search, smart group, or static group. The extension scans every device in that scope for uploaded attachments and shows live progress.
- **Results** — Only devices that actually have attachments are listed (sorted by count): each shows the device name (click to open the device in a new tab), how many attachments it has, and each file's name + size.
- **No extra setup** — Computer attachments come from the Jamf Pro API (Read Computers, already granted by Quick Setup); mobile device attachments are read from the device record using your active Jamf Pro session, so no additional privileges are required.

### Packages — Usage Scan, Delete Unused, Download

- **Scan button** — On Settings → Computer Management → Packages, a "Scan Package Usage" button appears inline next to the pagination summary (or above the table in the Continuous table view). Click it to walk every policy and every Computer PreStage Enrollment for references to your packages.
- **Per-row column** — After the scan, a new "Used" column appears to the left of the row-select checkboxes with a green ✓ (used) or red ✗ (no usage) chip per row. Hover the green ✓ for a popover listing the policies and prestages that reference that package.
- **Inline delete** — Clicking a red ✗ confirms and then deletes the package via `/api/v1/packages/{id}`. Requires the `Delete Packages` privilege on the API role — auto-added by Quick Setup. The scan itself doesn't need any extra API privileges (it uses the captured Jamf Pro session token), so users without delete permission can still see which packages are unused.
- **Download button on the package page** — On an individual package (`Settings → Computer Management → Packages → {package}`), a "Download" button is added immediately to the left of "History". It resolves the package's file name and a short-lived presigned download URL through the Jamf Pro API and hands it to the browser's download manager, so the file lands in your Downloads folder under its real name; the signed URL never reaches the page. Runs on your active Jamf Pro session (on the API-client fallback path it needs `Read Packages` + `Read Jamf Cloud Distribution Service Files`, both auto-added by Quick Setup). Only packages stored in the Jamf Cloud Distribution Service can be downloaded — file-share distribution points have no API download path, and that case is explained in a modal rather than failing silently.

### DDM Explorer (full-content overlay)

A web port of the Jamf Concepts [Jamf DDM Explorer](https://github.com/Jamf-Concepts/DDM-Explorer) macOS/iOS app, built into Jamf Pro.

- A "DDM Explorer" button (next to "MUT" in the Extender sidebar panel) opens a Declarative Device Management explorer that takes over the main content area while the Jamf Pro sidebar stays visible. Browse Apple's `device-management` GitHub repo — Activations, Configurations, Assets, Management, Status — with a branch picker, search, and OS filter.
- The detail view renders parsed YAML: declaration type, supported OS versions, allowed scopes + enrollments, payload keys with nested subkeys, related status items, a Jamf Summary of expert notes, and notes.
- Build payloads with a type-aware form, save declarations locally, manage them, and send to a single test device. Pick the device by name or serial (computer / computer_user / mobile_device / mobile_user channels) — the extension resolves `managementId` automatically — or paste a Management ID.
- Send & Sync → POST to `/api/v1/ddm/device-declarations/{managementId}/{channel}` then sync. Remove & Sync wipes all declarations on the channel. Status reads back `/api/v1/ddm/{managementId}/status-items`.
- No setup: every Jamf Pro call uses your active in-browser session token — no URL/credential entry, no Test Connection, no extra API client privileges for DDM endpoints.
- Test-device exploration only — declarations may be reset/removed without notice; for production, use Blueprints.

### Compliance Integrations (Microsoft / conditional access)

- **Sidenav tab** — A new "Compliance Integrations" tab on every computer and mobile device detail page shows the device's conditional-access compliance: applicable, state, vendor (e.g. Microsoft Intune), and vendor device ID. Rendered in Jamf Pro's native pane format alongside Hardware / Security / etc.
- **Compliance Device ID column** — Advanced Computer Searches and Advanced Mobile Searches gain a "Compliance Integrations → Compliance Device ID" option in the Add Column dropdown.
- **Toggle** — Show/hide via the "Compliance Integrations" toggle in Preferences (popup + sidebar). Defaults on.

### Jamf Protect

- **Quick Setup** — Detects `*.protect.jamfcloud.com` tabs and creates a read-only API client automatically using the Auth0 JWT captured from your browser session. Credentials are stored per origin.
- **Computer Detail Panel** — When viewing a computer in Jamf Pro (`computers.html?id={id}`), if Protect credentials are configured, a "Jamf Protect" section appears at the top of the security side panel showing connection status (color-coded), last connection time, plan name, Protect agent version, and an alert summary grid showing High, Medium, and Low severity rows (color-coded: red, orange, yellow) with New and In Progress counts bucketed by 24h, 7d, and 30d time periods. The extension matches the computer by UDID across all configured Protect instances.
- **Panel Toggle** — The Jamf Protect section on device detail pages can be hidden/shown via the "Jamf Protect panel" toggle in Preferences. Defaults to on.
- **AI Visibility → Prevent Lists (Jamf Account)** — On the Jamf Account **AI Visibility** page (`account.jamf.com/ai-governance/{environmentId}/visibility`), a **"Configure Prevent Lists"** button sits to the left of the "N unique products in use" count (covering all products), and each product card gets its own **"Block {tool}"** link (scoped to that one tool). It reads the products and signing IDs directly from the page (no PDF upload), then opens a modal to tick which signing IDs to **block** — a checkbox for each tool's own signing ID plus one for each underlying process; **every checkbox is independent, nothing is checked by default, and ticking one never ticks another**. Each checked item becomes a Jamf Protect **Custom Prevent List** (block list, immediately active in every Plan deployed from Protect). The matching Jamf Protect instance is detected automatically from the environment being viewed (falling back to any configured Protect credentials). **At a glance, without clicking anything**, the page shows whether blocking is already configured: a green "Block Configured in Protect" pill appears next to each app and each already-blocked process, plus a summary pill ("All prevent lists configured (N)" or "N of M signing IDs blocked in Protect"). Signing IDs already on a Prevent List are badged "Already blocked" and skipped. Requires Jamf Protect credentials with a write-capable role.
- **AI Policy → Windows (Claude Code + Claude Desktop)** — Accessible from the Jamf Account **AI Governance → AI Policies** page (per-policy "Export for Windows" menu item + bulk "Download Policies for Windows" toolbar button — see "Export to Windows" below). Supports **two tools**: **Claude Code** and **Claude Desktop** (labelled **"Claude Cowork"** in the Jamf UI), each downloaded as a **.zip** of PowerShell deployment scripts. Both tools deploy **via the Windows registry**. **Claude Code** validates the policy's settings against the schemastore Claude Code settings schema (fetched live — wrong keys, types, and enum values are surfaced as errors/warnings) and includes an **MDM-agnostic** script that writes the settings as a **single JSON blob** to the registry (`HKLM\SOFTWARE\Policies\ClaudeCode` value `Settings`). **Claude Desktop** has no published schema, so validation is skipped and the policy deploys as-is, also **via the registry** but with **one string-encoded value per top-level setting key** (`HKLM\SOFTWARE\Policies\Claude` — Desktop reads no managed file on Windows). Either tool's scripts run through any endpoint-management tool, **plus optional Intune provisioning scripts** that — run on your own admin machine — authenticate to Microsoft Graph and **automatically create an Intune Platform Script** in your tenant to apply the policy to assigned devices (each embeds that tool's registry-writer script): a **Python** version (easiest — `pip install msal requests`, then a device-code "Sign in with Microsoft" that works with MFA, no app registration or secret) and a **PowerShell** version (`Connect-MgGraph`, requires the `Microsoft.Graph` module + Intune admin; commented app-registration path). Both print the Entra/Intune account requirements and ask you to confirm before signing in. Creating the Intune script requires that your sign-in carries the `DeviceManagementScripts.ReadWrite.All` permission (admin-consented) and an Intune admin role. The extension only generates scripts and never holds Intune/Graph credentials. Entirely local — no credentials, no Jamf Pro reads.
- **Export to Windows (Jamf Account AI Policies)** — On the Jamf Account **AI Governance → AI Policies** page (`account.jamf.com/ai-governance/*`), a **"Download Policies for Windows"** button in the list toolbar (inline with the search box and the All / Claude Code filter, far right) exports **every Claude Code and Claude Desktop policy at once** as a single `.zip` — one folder per policy plus an **"All Policy Import"** folder with combined PowerShell and Python scripts that create one Intune Platform Script per policy in a single run (each Intune script's display name carries the policy name + version; a mixed Claude Code + Claude Desktop bundle provisions correctly in one run). Each policy's three-dot menu also gains an **"Export for Windows"** item to download just that policy (named `{aitool}_{policyname}_version-{N}_{date}.zip`, with the full policy JSON as `metadata.json`). Both use the Jamf Account session automatically (no setup). **Claude Code** and **Claude Desktop** ("Claude Cowork") policies are exported at this time.

### Apple School Manager / Apple Business Manager (ASM / ABM)



- **Location / Organizational Unit Management** — Gear-icon button next to the Location / Organizational Unit nav entry opens a cascade-delete panel: move all users to a target location → (ASM only) move all classes → reclaim all in-use VPP licenses → transfer all available VPP licenses → delete the location. Click Users, Apps or Books in the summary for a searchable list (apps and books show in-use and total counts; free apps with unlimited licenses show **Unlimited**). Step-by-step progress indicators show each step in real time. A confirmation prompt names every location before any destructive action. Permission failures are shown, not hidden: Apps / Books rows read **No access** and a banner explains why. Uses the live admin console session — no stored credentials, no setup.
- **Searchable source picker** — The source dropdown now lists every location / organizational unit in the tenant instead of stopping at the first 200, and a search box above it finds one by name using the same server-side search the console's own picker uses. Matches show up as clickable rows you can select in one click (or with the arrow keys and Enter), and both dropdowns always keep the full set.
- **MDM Server Management** — Gear-icon button next to the **Management Services** nav entry (ABM) or the dots-menu button on MDM server rows opens a searchable, filterable list (by server name) of all MDM servers with last-connection date and device count; click a server to see who created it and when. Filter by "Not connected in (days)" and/or "Zero devices only". Select any servers and bulk-delete with a confirmation prompt listing each by name. Export the filtered set as CSV or JSON (optionally including who created each server, which takes longer). Uses the live console session — no stored credentials, no setup.
- **Works on both ASM and ABM** — Available on `school.apple.com` (Apple School Manager) and `business.apple.com` (Apple Business Manager). ABM uses "Organizational Unit" instead of "Location"; the classes step is omitted (ABM has no classes API). All other steps are identical.

### Mass Update Tool (MUT)

- **CSV-Based Bulk Updates** — Upload a CSV file to update Jamf Pro inventory records in bulk, inspired by the [MUT](https://github.com/jamf/mut) macOS app. Accessible via the "MUT" button in both the extension popup and the sidebar settings panel when on a Jamf Pro page.
- **Attribute Updates** — Update fields on Computers (23 fields + extension attributes), Mobile Devices (22 fields + EAs), and Users (9 fields + EAs). Blank cells are skipped; `CLEAR!` clears the value.
- **Scope Updates** — Add, remove, or replace members of Computer Static Groups, Mobile Device Static Groups, User Static Groups, Computer Prestage Enrollments, and Mobile Device Prestage Enrollments using a single-column CSV of identifiers.
- **Template Downloads** — Download pre-formatted CSV templates for all 8 update types directly from the modal. Attribute templates (Computers, Mobile Devices, Users) offer two options when clicked: "Pre-filled" fetches all identifiers from your Jamf Pro instance and downloads a CSV with the first column populated with real serial numbers or usernames; "Blank" downloads an empty template. Remaining columns are left blank so only the fields you fill in will be updated.
- **Record Preview** — After uploading a CSV, browse through records one at a time to verify values before submitting. Fields show "(unchanged)" for blank cells and "will be cleared" for `CLEAR!` values.
- **Background Processing** — Records are processed sequentially in the background service worker with per-record progress tracking. The popup can be closed and reopened without losing progress.
- **Cancel & Resume** — Cancel a running batch at any time. Reopen the popup to see current progress or results.
- **Results & Log** — After completion, see succeeded/failed counts with a scrollable error list. Download a CSV log of all results.

### Custom Jamf Pro Domains (Self-Hosted)

- **Self-Hosted Support** — Works out of the box with `*.jamfcloud.com` instances, and supports self-hosted or custom domain Jamf Pro instances (e.g., `jss.company.com:8443`, `jamfpro.mycompany.com`) after a one-time access grant from the extension popup.
- **Persistent Access** — The access grant is permanent across browser restarts. All features work identically on custom domains.
- **Per-Instance Management** — Add/remove custom domains from the extension popup. The sidebar panel (inside Jamf Pro) shows the list and supports deletion.

### macOS Keychain Integration

- **Encrypted Credential Storage** — Jamf Pro API credentials are stored in the macOS Keychain instead of unencrypted browser storage.
- **Safari App Gateway** — The Jamf Extender Safari app acts as the Keychain gateway for all browsers. Safari uses Keychain automatically; Chrome, Edge, and Firefox opt in via "Set Up Other Browsers" in the Safari app.
- **Cross-Browser Sharing** — Credentials saved in any browser are immediately available in all other browsers through a shared Keychain entry (service `com.jamf.jex`, account = Jamf Pro origin).
- **Automatic Migration** — Existing credentials in browser storage are migrated to Keychain on first launch after the helper becomes available. Falls back to browser storage if the Safari app is not installed.

### API Roles & Clients

- **Privilege Picker** — On any API role edit page, a panel appears beneath the native Privileges combobox with a resource-grouped CRUD grid, category filter pills (All / Selected / Create / Read / Update / Delete / Other), text search, and **paste-to-filter** support (paste a CSV/newline-separated list of privilege names to instantly filter and highlight only those).
- **Bulk Operations** — "Select All Visible" toggles everything currently filtered; "Select From Input" selects only the entries matched by a pasted CSV; "Deselect All" clears the entire role.
- **Save Role** — Saves selected privileges directly via the Jamf Pro API (POST for new roles, PUT for existing) without needing to click through the native save flow. New roles auto-redirect to their edit URL after creation.

### VPP Licenses

- **VPP License Low-Balance Alert** — On the mobile device apps and Mac apps list pages, an orange pill appears to the left of the "New" button when any app's remaining VPP licenses fall below your threshold (configurable in the popup or sidebar Preferences, default 10%). Click the pill to open a drawer listing every app under the threshold with its current Remaining count and a header that shows the live "{N} app(s)" total.
- **Ad-hoc Threshold Tuner** — The drawer includes an inline threshold input that re-filters the list on the fly without changing the saved preference. Each row links to the app's detail page in a new tab so you can replenish licenses without leaving the list view.
- **VPP Dashboard Widget** — The Jamf Pro dashboard's "Inventory information" section gets a "VPP Licenses" card that reports how many Mobile and Mac apps are below your threshold in one place, with an expandable per-app list. The widget background-fetches the legacy mobile apps and Mac apps list pages, parses them locally, and links each row to its app detail in a new tab. No API calls or extra permissions — uses your existing session cookie. Show/hide via the **"Apps & Books widget (dashboard)"** toggle in Preferences (popup + sidebar). Defaults on; live, no reload.

### Home Screen Layout Visual Builder

- **Visual Builder button** — On iOS configuration profile edit pages with a Home Screen Layout payload, a **Visual Builder** button opens a fullscreen overlay with an iPhone or iPad mockup of the layout.
- **Drag and drop** — Move apps between the dock, every page, and the picker pane on the right. Apps already on the layout grey out so you can't add them twice. Drop the whole upper area or the dock area for "snap to grid" placement; cross-page drag works via dwell on the prev/next arrows or by dropping straight onto the page-thumbnail strip.
- **Inline trash** — A trash entry sits at the bottom of the page-thumbnail strip during a drag — drop a tile on it to remove without scrolling back to the picker. Removed apps reappear in the picker's inventory list.
- **Real App Store icons** — The picker shows actual artwork for each inventory app, resolved lazily via iTunes Lookup as rows scroll into view (rate-limited, batched, cached). A continuous sweep retries any icons that didn't land on the first pass.
- **Picker** — Pulls your mobile-device-apps inventory directly from the Jamf Pro API (`/JSSResource/mobiledeviceapplications`), plus a hardcoded Apple stock apps list and a paste-URL form for Web Clips. Chunked render keeps the initial paint fast even at 10,000 apps; type-to-search narrows the full list.
- **Folders** — Drop "New Folder" on a page, click the folder tile to open a 3×3 editor, drag apps in, rename, or delete. Folder delete releases the apps inside back to the picker so you can re-place them.
- **Apply** — Writes the new layout via Jamf Pro's existing AJAX endpoints. The bridge handles the iframe reloads Jamf triggers on page-count and folder changes.

### General

- **Developer mode (hidden, session-only)** — Add `?developer=true` to the URL of any page Jamf Extender runs on and refresh. A **Developer** section (badge: `session`) appears in the Extender flyout and the toolbar popup, listing each pre-release feature as a toggle — all off until you flip them — plus **Exit developer mode** (`?developer=false` + refresh also exits). It applies across every site the extension runs on, is never written to your saved preferences or included in a preferences export, and resets when the browser closes. No features are gated right now.
- **Persistent Status Pill** — Always-visible indicator showing extension state (awaiting login, needs configuration, credentials expired, permissions needed, or active). Appears on Jamf Pro and Security Cloud pages; on Protect / RADAR / Manager for Android the sidebar panel replaces it (restorable via the pill preference).
- **Nav Bar Shortcuts** — Bookmark any Jamf Pro page as a quick-link shortcut button in the top navigation bar. Click "Add Current Page" in the sidebar Shortcuts section to add it. Shortcuts appear as pill-shaped buttons centered in the top nav bar, with active-page highlighting. Two scopes: **This Portal** stores a full URL scoped to one Jamf Pro instance, and **Global (All Portals)** stores a path-only string ("/computers.html") that resolves to whichever portal is currently open — perfect for pages that have no instance-specific ID. Manage both scopes (edit, reorder, delete) in the sidebar panel's Shortcuts section.
- **Sidebar Settings Panel** — An "Extender" button in the left navigation opens a flyout panel with the same settings as the toolbar popup. On Jamf Pro the button sits in the sidebar navigation (above "Resource Center") and the panel includes everything: MUT button (opens full Mass Update Tool overlay inline), Preferences (shimmer, hide dashboard setup cards, Security Cloud panel toggle, Jamf Protect panel toggle, nav bar color), Shortcuts (list, reorder, edit, delete, add current page), Portal Groups (add/delete, with optional Security Cloud and Protect linking), and Configurations (Quick Setup, manual credential entry). **Jamf Protect, Jamf Security Cloud (RADAR) and Jamf Manager for Android** get the same panel from their own left navigation ("Protect Extender" / "Security Cloud Extender", replacing the status pill there): the portal's own credentials are front-and-center in Configurations, Shortcuts/Preferences work the same, and Jamf-Pro-only tools (MUT, Portal Groups, custom domains) are hidden. Closes on re-click, click outside, Escape, or page navigation. Panel repositions when the sidebar collapses/expands.
- **Pre-scan Permission Checks** — Before a scan runs, the extension probes the required endpoints with the **same session-first auth the scan uses**; if your sign-in (or the API-client fallback) can't read them, the scan is blocked with a clear message and a link to re-run Quick Setup
- **Nav Bar Color** — Customize the Jamf Pro top navigation bar color via a color picker in the extension popup under **Preferences**. Changes apply live without page reload. Click "Reset" to restore the default.
- **Nav Bar Label** — Pin a custom text label (e.g. `PRODUCTION`, `STAGING`) next to the nav icon cluster, per Jamf Pro instance.
- **Instance Label (global)** — A second, independent label that can sit beside the nav label. Enable the **Instance label** toggle in Preferences and every instance you manage auto-populates with its hostname prefix (`overview.jamfcloud.com` → `overview`). Pick the pill's background and text colors with the global color pickers — applied consistently across every instance. Both labels can be shown at once.
- **Shimmer Underlines** — Animated gradient underlines on all hoverable/interactive elements (group names, counts, scope cells, profile status links) to signal interactivity. Can be toggled on/off in the extension popup under **Preferences**.
- **Hide Dashboard Setup Cards** — Hides the Setup Tasks container on the Jamf Pro dashboard. Can be toggled on/off in the extension popup under **Preferences**.
- **Auto-Scan Group Usage** — By default, smart group usage scanning requires clicking a "Scan for Smart Group Usage" button on the smart groups list page. Enable "Auto-scan group usage on load" in **Preferences** to automatically scan when the page loads (previous behavior).
- **Export / Import Preferences** — Under **Configurations → Preferences & Shortcuts** (popup + sidebar), export your settings to a JSON file and import them on another browser. Carries over everything except credentials — all preference toggles, the VPP threshold, instance-label settings, per-origin nav bar colors and labels, shortcut colors, shortcuts (global and per-instance), portal groups, and custom domains. **Credentials are never included.** Works across Chrome, Edge, Firefox, and Safari. Import confirms before replacing existing settings.

### Portal Groups Setup

Portal groups link a Jamf Pro instance to a Security Cloud customer ID and/or a Jamf Protect origin, enabling cross-platform device lookups:

1. Set up at least one **Jamf Pro** instance (via Quick Setup or Manual Setup)
2. Set up at least one **Security Cloud** instance and/or one **Jamf Protect** instance
3. Click the **Jamf Extender** icon in your browser toolbar
4. In the **Portal Groups** section, enter a group name (e.g., "Dev" or "Prod")
5. Select the Jamf Pro instance from the dropdown
6. Optionally select a Security Cloud customer ID and/or a Jamf Protect instance (at least one is required)
7. Click **Add Group**

Now, when you view a device detail page in that Jamf Pro instance, the Security Cloud and/or Protect panels will appear automatically.

### Manual Setup

1. In Jamf Pro, go to **Settings > API Roles and Clients**
2. Create an API role with these privileges:
   - Read Computers
   - Read Smart Computer Groups
   - Read Static Computer Groups
   - Read Policies
   - Read macOS Configuration Profiles
   - Read Restricted Software
   - Read Mac Applications
   - Read Patch Policies
   - Read eBooks
   - Read Webhooks
   - Read Mobile Devices
   - Read Smart Mobile Device Groups
   - Read Static Mobile Device Groups
   - Read iOS Configuration Profiles
   - Read Mobile Device Applications

   > **Note:** Blueprint scanning uses the browser session's Auth0 JWT (Platform API), not the API client — no blueprint-specific permissions are needed on the API role.

   > **Note:** In normal use these read privileges are exercised by your **active Jamf Pro sign-in session**, not the API client — the API client's read access is only a fallback for when no session has been captured. The API client's write privileges (`Create Categories`, `Delete Packages`) are what actually gate the extension's user-initiated write actions.

3. Create an API client assigned to that role
4. Click the Jamf Extender icon, expand the **Configurations** section, then the **Manual** subsection, select "Add new…" from the Portal dropdown, choose "Jamf Pro" as the type, and enter your Jamf Pro URL, Client ID, and Client Secret (or choose "Security Cloud" to enter JSC credentials, or "Jamf Protect" to enter Protect credentials)

## Usage

Once configured, navigate to any of these Jamf Pro pages:

| Page                                       | What you get                                                                                                                                                                                                                                                                                                               |
| ------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Any Jamf Pro page (⌘K or nav search button) | Spotlight command palette — fuzzy search across computers, mobile devices, users, policies, profiles, scripts, packages, groups, buildings, departments, categories, sites + a full Settings/nav index; scoped queries (`serial:`, `id:`, `policy:`, `os:`, `app:`, `settings:`, …); keyboard-navigable; uses your session (read-only, no setup)                                                     |
| Any supported console — Jamf Pro, Jamf Protect, Jamf Security Cloud, Jamf Manager for Android (left navigation) | **Extender sidebar panel** — an "Extender" / "Protect Extender" / "Security Cloud Extender" button at the bottom of the console's own left nav opens the full settings flyout beside it; portal credentials front-and-center, Jamf-Pro-only tools hidden elsewhere |
| Any Jamf Protect / Jamf Security Cloud page (⌘K or nav search button) | Spotlight navigation launcher — type a console page name (Alerts, Plans, Analytics, Devices, Reports, Settings, sub-pages like Web Protection / Exceptions, …) and jump there by the console's own real route. Also searches computers on Jamf Protect and devices (by user name / email / device type) on Jamf Security Cloud; reuses your signed-in session, no setup |
| Smart Computer Groups list                 | Hover popovers on names/counts, "Where it's used" drawer per group, scan status bar with nesting badges                                                                                                                                                                                                                    |
| Smart Computer Group detail                | Inline device table with serial numbers below the group info                                                                                                                                                                                                                                                               |
| Smart Mobile Device Groups list            | Same as computer groups but for mobile devices — popovers, drawers, scan bar                                                                                                                                                                                                                                               |
| Smart Mobile Device Group detail           | Inline device table with serial, Wi-Fi MAC below the group info                                                                                                                                                                                                                                                            |
| macOS Configuration Profiles list          | Payloads drawer per profile, Compare Profiles side-by-side modal, scope hover with group membership, Completed/Pending/Failed status popovers                                                                                                                                                                              |
| iOS Configuration Profiles list            | Payloads drawer per profile, Compare Profiles side-by-side modal, scope hover with group membership, Completed/Pending/Failed status popovers                                                                                                                                                                              |
| Policies list                              | Hover popovers on Scope column, risk report bar for Ongoing + Recurring Check-in policies                                                                                                                                                                                                                                  |
| Blueprints list                            | Hover popovers on blueprint cards — settings breakdown (DDM, passcode, software update, etc.) and resolved scope with device-level CSV export                                                                                                                                                                              |
| Computer search results                    | "Columns" picker + "Export CSV" toolbar — add inventory fields and Extension Attribute columns, reorder / hide, export                                                                                                                                                                                                     |
| Mobile device search results               | Same column picker + Export CSV as the computer search, including Extension Attributes                                                                                                                                                                                                                                     |
| Computers / Mobile Devices search          | "Attachments" option in the search query-type dropdown — pick a search/group and scan its devices for uploaded attachments (device name opens in a new tab, count, file names + sizes)                                                                                                                                     |
| Licensed Software list                     | Application Usage Report + Unused App Search with time-range selector, advanced computer search picker, saved searches, and CSV export                                                                                                                                                                                     |
| Change Management Logs                     | Advanced filter bar (Username, Object Type, Object Name, Action) with live row count, Clear, and Export CSV                                                                                                                                                                                                              |
| Mobile device apps list                    | Security Cloud app risk badges (HIGH/MEDIUM/LOW) inline next to each app name (requires Portal Group); **VPP low-license alert pill** to the left of "New" with click-through drawer of apps under the configurable threshold; **Deployment column** (Self Service vs Install Automatically) after Source |
| Mac apps list                              | **VPP low-license alert pill** to the left of "New" with click-through drawer (App Name / Remaining), ad-hoc threshold tuner, links open in a new tab                                                                                                                                                                      |
| Mobile device app detail                   | Live XML/Plist validator on the AppConfig editor — bracket/tag/plist checks, line-number gutter, inline issue list (no credentials required)                                                                                                                                                                               |
| API Role edit                              | Privilege Picker panel — resource-grouped CRUD grid, category filters, paste-CSV to filter, bulk select, direct save via API                                                                                                                                                                                               |
| Packages list (Settings → Computer Mgmt)   | "Scan Package Usage" button next to the pagination summary; new "Used" column to the left of the checkbox column with green ✓ / red ✗ chips showing whether the package is referenced by any policy or computer prestage; hover ✓ for the list of policies/prestages; click ✗ to delete the package via `/api/v1/packages/{id}` (requires `Delete Packages` privilege)         |
| Package detail page (`…/packages/{id}`)     | "Download" button added to the left of "History" — downloads the package file via a presigned Jamf Cloud Distribution Service URL resolved in the background (JCDS-hosted packages only)                                                                                     |
| Any Jamf Pro page (sidebar panel)          | "DDM Explorer" button (next to MUT in the Extender panel) opens a full-content overlay: browse Apple's `device-management` GitHub repo, build/save declarations and predicates, send to a single test device (search by name/serial or paste a Management ID), trigger sync, read back DDM status items — all using your in-browser session token                          |
| Dashboard                                  | Inline "Request acceptance:" status next to the Jamf Pro version — expandable per-bucket `oneMinute` acceptance rates; **VPP Licenses widget** in the Inventory information section listing Mobile + Mac apps below the configured threshold (background-fetches the apps list pages, no API calls)                                 |
| Computer detail                            | Security Cloud side panel (requires Portal Group) + Jamf Protect status section (requires Protect credentials) + Compliance Integrations sidenav tab (Microsoft / conditional access)                                                                                                                                      |
| Mobile device detail                       | Security Cloud side panel (risk, status, enrollment, last update, DNS traffic, threats, vulnerability per-software breakdown) with link to Security Cloud (requires Portal Group) + Compliance Integrations sidenav tab                                                                                                    |
| Computer / Mobile advanced search          | "Compliance Integrations → Compliance Device ID" column option in the Add Column dropdown (per-row Microsoft / conditional-access lookup)                                                                                                                                                                                  |
| Jamf Account → AI Visibility (account.jamf.com/ai-governance/{env}/visibility) | "Configure Prevent Lists" button left of the "N unique products in use" count (all products) + a "Block {tool}" link on each product card (one tool) — reads products + signing IDs from the page (no PDF), tick which signing IDs to block (independent checkboxes, nothing checked by default) and each becomes a Jamf Protect Custom Prevent List; the Protect instance is auto-detected from the environment, already-blocked IDs are badged + skipped (requires Protect credentials with a write-capable role) |
| Jamf Account → AI Governance → AI Policies (account.jamf.com/ai-governance/*) | "Download Policies for Windows" button in the list toolbar exports every Claude Code and Claude Desktop ("Claude Cowork") policy at once as one .zip (a folder per policy + an "All Policy Import" set of PowerShell/Python Intune scripts); each policy's three-dot menu also has an "Export for Windows" item for a single policy. Both deploy via the Windows registry — Claude Code as a single JSON blob (schema-validated), Claude Desktop as one value per setting (no schema). Uses the Jamf Account session automatically — no setup |
| Apple School Manager (school.apple.com) | Gear-icon button next to the Location nav entry opens the **Location Management** panel — cascade delete (move users → move classes → reclaim VPP licenses → transfer licenses → delete). Dots-menu opens the **MDM Server Management** panel — filterable list, bulk delete, CSV/JSON export. No setup — rides your live ASM session. |
| Apple Business Manager (business.apple.com) | Same as ASM — gear-icon button opens the **Organizational Unit Management** panel (cascade-delete, minus the classes step). A second gear-icon button next to **Management Services**, and the dots-menu on MDM server rows, open the **MDM Server Management** panel. No setup — rides your live ABM session. |

The **status pill** next to the Jamf Pro logo shows the current extension state (not shown on `*.protect.jamfcloud.com`, `radar.wandera.com`/`*.manager-for-android.jamfcloud.com` — replaced by the sidebar panel there — or `account.jamf.com` pages):

- **Gray** "Awaiting Login" — on the login page
- **Yellow** "Configure Extension" — logged in but no credentials for this instance (click for instructions)
- **Red** "Re-run Quick Setup" — credentials expired or invalid (click for instructions)
- **Yellow** "Update Permissions" — credentials work but some resource types returned 403 (click for the permissions modal)
- **Blue** "Update Available" — a newer version exists on GitHub (click for update instructions)
- **Green** "Extension Active" — everything working

To report a security vulnerability, see [SECURITY.md](SECURITY.md).
