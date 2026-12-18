# Changelog

Every production push that changes application behavior must add a versioned entry here and update the version in `package.json`.

## [0.27.7] - 2026-12-18

### Fixed

- Keep Delete invoice in the toolbar and align record action buttons across invoices, clients, tickets, subscriptions, and Core Assets.
- Use consistent address typography in the Clients list and omit punctuation for missing address parts.
- Show original invoice numbers for imported invoices while preserving internal record IDs.

## [0.27.6] - 2026-12-18

### Fixed

- Remove directory and mobile headers from the visible layout when a record is open, keeping invoice actions accessible.

### Changed

- Replace sticky directory banners with in-flow headings and unify record toolbars, navigation, and workspace styling.

## [0.27.5] - 2026-12-18

### Fixed

- Open invoices and subscriptions on All dates so historical invoices and future billing dates remain visible.
- Pass the selected client directly when opening a directory from the client record.
- Keep the detail toolbar visible when an invoice is open.

### Changed

- Share client address fields between create and edit forms, and standardize workspace colors, typography, and form controls.

## [0.27.4] - 2026-08-14

### Added

- Added a category-first Core Asset creation menu with dedicated full-page forms for configurations, passwords, applications, printing, wireless, LAN, and WAN records.
- Added Taxes beneath Payments with searchable tax-rate management, full-page create/edit forms, delete confirmation, local storage support, and D1 persistence.
- Added the `0027_tax_rates.sql` migration and automatic tax-table compatibility setup.

### Changed

- Enlarged the Core Assets category navigation, labels, count badges, spacing, and click targets.
- Standardized table containers, typography, link emphasis, important values, rounded corners, and page titles throughout the workspace.
- Increased invoice and directory table text for more consistent readability.

## [0.27.3] - 2026-08-13

### Changed

- Standardized record-page headers, sidebar alignment, action buttons, Core Asset creation, and data tables across the workspace.
- Centered payment methods, payment amounts, and invoice numbers within the Payments table.
- Added an in-app warning when a Managed IT subscription does not cover a newly selected ticket service board.

### Fixed

- Atomically switches an uncovered subscription ticket to hourly billing only after the user confirms the service-board change.

## [0.27.2] - 2026-08-09

### Changed

- Removed the redundant Core Asset credential reveal action from the visible record header.
- Enlarged credential labels, values, links, and action controls on desktop and mobile.

### Security

- Added a password-free credential details route for username and URL display.
- Kept password decryption behind the explicit, audited Show password action instead of loading the secret with the record.

## [0.27.1] - 2026-08-09

### Changed

- Restored the full desktop application canvas to 100% scale.
- Increased typography across navigation, tables, forms, controls, badges, tickets, invoices, Core Assets, credentials, and Documentation.
- Kept the responsive mobile layout proportional while improving small labels and navigation text.

## [0.27.0] - 2026-08-09

### Added

- Added full-page Core Asset records and creation with expanded configuration, wireless, printing, LAN, WAN, application, and credential fields.
- Added client-filtered directory routing and client-level metrics for contacts, billing, Core Assets, tickets, subscriptions, invoices, and estimates.
- Added consistent in-app save confirmations and unsaved-change protection for record forms, documentation, ticket time, statuses, and service-board changes.

### Changed

- Standardized workspace typography, cards, forms, tables, and record layouts around the Kindred Innovia interface system while preserving the existing navigation.
- Updated credential and MFA records with automatic 30-second refresh, a circular expiration indicator, and clearer password-record behavior.
- Reworked Documentation saves and record editing to use consistent Save changes actions and confirmation prompts.

### Fixed

- Prevented edited records from being discarded silently when navigating, closing a form, refreshing, or leaving the app.
- Corrected Core Asset schema compatibility for wireless, configuration, and category-specific details.
- Improved client-linked navigation and removed unnecessary client-facing internal identifiers.

## [0.26.0] - 2026-08-09

### Added

- Added workspace-wide Assets and Accounts directories with client filtering and direct secure-account records.
- Added branded ticket PDF exports with work logs, customer updates, payments, and balances.
- Added editable service-board and named subscription billing cards to ticket records.
- Added permanent invoice deletion with cleanup of related payments, line items, tasks, conversion links, and subscription run records.

### Changed

- Removed the ticket-level expense dock and its obsolete Expenses navigation tab.
- Reworked Assets and Accounts to match the Contacts directory layout on desktop and mobile.
- Payment deletion now reopens paid invoices as Sent or Overdue according to the due date.

### Fixed

- Restored saved rich-text document contents when reopening Documentation records.
- Corrected collapsed-sidebar logo and expand-arrow centering.
- Prevented credential action buttons from shrinking outside their borders.
- Displayed actual subscription package names, including Standard Package, in ticket billing controls.

## [0.25.4] - 2026-08-08

### Fixed

- Included the exact missing table or column in safe database-schema error responses so failed saves can be repaired without access to retained Worker logs.

## [0.25.3] - 2026-08-08

### Added

- Added an Explorer-style documentation library with nested folders and folder breadcrumbs.
- Added drag-and-drop document filing, document and folder renaming, and subfolder creation.
- Added an in-app unsaved-changes guard when switching documents, opening folders, or leaving Documentation.

### Fixed

- Added automatic repair for incomplete Documentation tables and diagnostic references for failed write requests.
- Extended scaled creation pages through the full viewport and contained form fields in a rounded canvas without border bleed.
- Standardized record-header actions with consistent pill sizing, spacing, typography, and destructive, primary, and neutral button treatments.

## [0.25.2] - 2026-08-08

### Fixed

- Removed legacy desktop navigation symbols that overlapped the new functional SVG icons.
- Made document saves resilient to a follow-up workspace refresh failure and select newly created documents by their returned ID.
- Added more reliable D1 document existence checks before saving edits.
- Extended the blue workspace canvas through the full viewport and all scrollable content instead of exposing the legacy tan background.
- Added secure editing and permanent deletion for client credential records, including password and MFA replacement or removal.
- Hid the floating ticket-expense dock on mobile and centered confirmation dialogs within mobile safe areas.
- Repaired legacy D1 invoice workflow schemas automatically and added existing-estimate line editing for hour and rate changes.
- Added explicit in-app confirmation before converting estimates to invoices or invoices back to estimates.
- Redesigned report PDF exports with Kindred Innovia branding, graphical KPI cards, structured tables, alternating rows, and page footers.
- Added `@` documentation and client-scoped `#` credential references to text fields without exposing stored passwords or MFA secrets.
- Added guarded client deletion and exposed existing delete actions directly inside credential edit forms.
- Redesigned full-page record creation as a spacious workspace with grouped fields, contextual summaries, and a persistent action bar.
- Added ticket receivables and payments, live hourly ticket balances, client-level payment entry, and searchable payment allocation across open invoices and tickets.
- Added inline status dropdowns to invoice, estimate, and ticket preview lists with immediate persistence and paid-balance safeguards.
- Made documentation folders real navigable locations with folder-specific URLs, headings, filtering, and visible active-folder treatment.

## [0.25.1] - 2026-08-08

### Fixed

- Added functional icons for Contacts, Items, Subscriptions, Tickets, Expenses, and Tasks in desktop and mobile navigation.
- Prevented the collapsed desktop-menu preference from hiding labels in the mobile tab bar and More menu.

## [0.25.0] - 2026-08-05

### Added

- Added a Documentation workspace between Reports and Settings for internal pricing, policies, procedures, and business reference material.
- Added workspace-isolated document folders, searchable document lists, formatted rich-text editing, mobile document editing, and persistent D1-backed document storage.
- Added create, update, and delete document APIs with server-side HTML filtering and Zero Trust workspace scoping.
- Added subscription editing and deletion from the subscription detail workspace.
- Added an explicit active-subscription removal warning that identifies the assigned client and linked tickets before deletion.

### Fixed

- Extended the blue application canvas through the full viewport so the legacy tan body background cannot appear beneath short pages.
- Subscription deletion now removes the plan from its assigned client and changes linked tickets to hourly billing instead of leaving stale subscription references.

## [0.24.0] - 2026-07-30

### Added

- Added an iOS-optimized layout below 768px with safe-area support, a compact branded app header, five-tab bottom navigation, an app-style More sheet, touch-sized controls, stacked forms, card-style record lists, and mobile document workspaces.

### Changed

- Removed desktop minimum-width constraints on small screens while preserving the existing desktop interface above the mobile breakpoint.

## [0.23.3] - 2026-07-30

### Changed

- Updated invoice lists to label the remaining amount as “Balance due,” show the current outstanding balance instead of the original invoice total, and align the amount directly beneath its column title.

## [0.23.2] - 2026-07-30

### Fixed

- Refresh the currently open invoice immediately after recording a payment so its paid amount, balance, payment history, and available actions update without a manual page reload.

## [0.23.1] - 2026-07-25

### Changed

- Expanded the shared full-page record creation layout so tickets, clients, items, subscriptions, payments, expenses, and tasks use a roomier invoice-style workspace.
- Increased form label, input, select, text-area, and action sizing for better readability while retaining responsive behavior.

## [0.22.9] - 2026-07-21

### Added

- Ticket creation now warns when the selected active subscription has no included time remaining.
- The warning names the subscription package and explains that tracked work will be billed at the client hourly rate.

## [0.22.8] - 2026-07-21

### Added

- Added prorated overtime billing to subscription-backed tickets after the shared hourly allotment is depleted.
- Ticket details now show allocated overtime hours, hourly rate, overtime charge, and remaining covered subscription time.

## [0.22.7] - 2026-07-21

### Fixed

- Replaced generic browser buttons in confirmation dialogs, modal action rows, account controls, and modal headers with consistent Kindred secondary-button styling.
- Added matching hover, focus, disabled, and dark-mode states for secondary application actions such as Keep editing.

## [0.22.6] - 2026-07-21

### Added

- Added one-time custom expenses and saved expense-catalog entries to invoice and estimate item pickers.
- Saved expenses fill their description and total cost while retaining an expense reference on the line item.

## [0.22.5] - 2026-07-21

### Fixed

- Centered payment and balance amounts beneath their table headings and increased spacing between the financial columns.

## [0.22.4] - 2026-07-21

### Added

- Added invoice-level payment editing and deletion controls while invoice editing is enabled.

### Fixed

- Replaced the incomplete detail-tab underline with a full active-tab highlight across Additional, Notes, Tasks, and Payments.

## [0.22.3] - 2026-07-21

### Added

- Added a dedicated Contacts tab to client records with contact counts and the existing add-contact workflow.
- Added a focused account-details overview to the Client tab.

## [0.22.2] - 2026-07-21

### Added

- Added a client Subscriptions tab showing recurring service status, included and used hours, remaining time, overage, recurring amount, and next billing date.
- Client subscription rows now open the complete subscription detail workspace.

## [0.22.1] - 2026-07-21

### Changed

- Client ticket lists now show open tickets by default, optionally reveal closed tickets, and open the full ticket workspace when selected.

## [0.22.0] - 2026-07-19

### Added

- Added CSV and generated PDF exports to completed financial reports.
- Added shared Year to Date, Current Month, All Time, and Custom Range report scopes, defaulting to Year to Date.
- Added a Total Revenue dashboard card based on payments received year to date.

### Changed

- Dashboard billing metrics now default to the Year to Date period and display four responsive KPI cards.

## [0.21.4] - 2026-07-19

### Fixed

- Added horizontal scrolling to data tables and full workspaces when browser zoom makes content wider than the viewport.
- Added independent vertical scrolling to the fixed sidebar and overflow handling to full-page screens and dialogs.

## [0.21.3] - 2026-07-19

### Added

- Subscription rows now open a full detail workspace.
- Added included, used, remaining, and overage hour totals with linked-ticket activity.

## [0.21.2] - 2026-07-19

### Changed

- Ticket creation now restores the last contact used for each company or defaults to an authorized contact when no prior choice exists.
- Technical Support now visibly defaults to an active Managed IT subscription for the selected company.
- Moved Service Board directly below the ticket title.

## [0.21.1] - 2026-07-19

### Changed

- Simplified dashboard KPIs to Sent Invoices, Payments Collected, and Payments Due.
- Removed draft, quote, and separate overdue KPI cards; overdue counts now appear inside Payments Due.
- Added coordinated blue, teal, and amber visual treatments for the remaining billing cards.

## [0.21.0] - 2026-07-19

### Added

- Added optional time logging directly from Internal and External ticket notes.
- Added External-note client delivery intent, per-ticket recipient lists, and persistent delivery metadata for the future email integration.

### Security

- Client delivery controls are unavailable for Internal notes, and recipient addresses are validated before storage.

## [0.20.0] - 2026-07-19

### Changed

- Split ticket updates and notes into External and Internal tabs with independent counts and filtered timelines.
- Renamed public customer updates to External and private technician notes to Internal throughout the ticket UI while retaining API compatibility.

## [0.19.11] - 2026-07-19

### Added

- Built the Commission report with user, status, date, commission-type, and invoice-payment filters.
- Added fixed and percentage commission calculations with paid and pending totals.

## [0.19.10] - 2026-07-19

### Added

- Built the Credits and Pre-payments report with client, date, and application-status filters.
- Added credit, prepayment, total-value, and available-balance summaries with ledger detail.

## [0.19.9] - 2026-07-19

### Added

- Built the Invoices by Client report with client, status, tag, and invoice-date filters.
- Added invoice totals and optional detailed invoice-line reporting.

## [0.19.8] - 2026-07-19

### Added

- Built the Subscription List report around subscription next-run dates.
- Added scheduled value, active subscription, managed-IT allotment, and recurring schedule details.

## [0.19.7] - 2026-07-19

### Added

- Built the Tax Report with invoice-sent or payment-collected revenue models and expense-type filtering.
- Added sales-tax, expense-tax, net-tax summaries, and detailed or summarized tax activity.

## [0.19.6] - 2026-07-19

### Added

- Built the dedicated Revenue by Client report with invoice-sent or payment-collected revenue models.
- Added date filtering, client-name or revenue ordering, revenue shares, and client activity totals.

## [0.19.5] - 2026-07-19

### Added

- Built the Profit and Loss report with invoice-sent or payment-collected revenue models.
- Added date filtering, expense-tax treatment, net-profit and margin summaries, and expense-category detail.

## [0.19.4] - 2026-07-19

### Added

- Built the Payments Collected report with payment-method, date, prepayment, other-income, tag, and detail-level options.
- Added payment totals and detailed or payment-method summary results.

## [0.19.3] - 2026-07-19

### Added

- Built the Item Sales report with invoice-line filters, date basis, unpaid handling, ordering, and discount allocation.
- Added quantity, gross sales, allocated discount, and net-sales summaries with detailed item rows.

## [0.19.2] - 2026-07-19

### Added

- Built the Expense List report with date, category, vendor, order, and grouping options.
- Added expense totals, tax totals, and grouped report detail generated from workspace expenses.

## [0.19.1] - 2026-07-19

### Added

- Built the Client Statement report with client, status, tag, date-range, and paid-invoice filters.
- Added statement totals and matching invoice activity after running the report.

## [0.19.0] - 2026-07-19

### Added

- Added twelve report submenu destinations with refresh-safe report URLs.
- Added styled placeholder workspaces for report layouts that are still being defined.

### Changed

- Moved the existing financial activity report under Revenue by Client.

## [0.18.2] - 2026-07-19

### Changed

- Dashboard and all menu-page headers now remain sticky at the top while content scrolls.
- Sticky headers use consistent light and dark scroll shadows and remain above tables and cards.

## [0.18.1] - 2026-07-19

### Added

- Reserved `POST /api/helpdesk/inbound-email` for a future signed email-provider webhook.
- Added a stable `EMAIL_INGEST_NOT_CONFIGURED` response for future integration testing.

### Security

- The reserved inbound-email route fails closed with HTTP 501 and performs no parsing, ticket creation, or database writes.

## [0.18.0] - 2026-07-19

### Added

- Subscriptions can be designated as Managed IT services with a shared hourly support allotment.
- Tickets now have a service board selector defaulting to Technical Support.
- Technical Support tickets automatically inherit the client's active Managed IT subscription.
- Ticket plan usage shows remaining included hours or hourly overage value after the allotment is depleted.

### Security

- Managed-service routing and client hourly-rate fallback are resolved and validated by the server rather than trusted from browser input.

## [0.17.0] - 2026-07-19

### Changed

- Client, contact, asset, account, item, subscription, payment, expense, ticket, and task creation now opens as a full workspace page instead of a centered modal.
- The side menu remains visible and usable while creating records.
- Creation pages now use the same full-page Kindred styling in light and dark modes.

## [0.16.0] - 2026-07-19

### Added

- Invoice records now include a Tasks tab showing tasks linked to that invoice.
- Ticket records now include an in-record Tasks section reached from the ticket workspace tab.
- Linked task views show title, task number, due date, assignee, and status.

## [0.15.9] - 2026-07-19

### Added

- New tasks must be linked to exactly one existing invoice or helpdesk ticket.
- Task client ownership is inherited from the selected parent record and validated server-side.
- The task list now displays and searches the linked invoice or ticket reference.

## [0.15.8] - 2026-07-19

### Changed

- Restored the original rounded Kindred ticket workspace instead of the later ConnectWise-inspired compact layout.
- Retained functional ticket navigation, deletion, status, notes, time tracking, expenses, and record URLs.

## [0.15.7] - 2026-07-19

### Fixed

- The Preparing your workspace screen now fills the entire viewport at the app's 80% display scale.
- Protected-workspace loading errors no longer leave a grey strip below the blue background.

## [0.15.6] - 2026-07-16

### Added

- App sections now use readable browser paths and remain selected after refresh.
- Invoice, client, and helpdesk ticket records now have direct, refresh-safe URLs.
- Browser Back and Forward navigation now restores the matching app screen.

## [0.15.5] - 2026-07-16

### Fixed

- Invoice saving now exits the busy state after refreshing the saved invoice in place.
- Successful item saves return the invoice to preview mode instead of remaining frozen on Saving.
- Invoice status updates now clear their busy state after refreshing.

## [0.15.4] - 2026-07-15

### Changed

- Saving invoice item changes now refreshes and keeps the saved invoice open.
- Invoice status updates also remain on the current invoice.

### Added

- Invoice and estimate editors include a Cancel Changes action.
- Unsaved document changes trigger an in-app warning before sidebar navigation.
- Browser refresh, tab close, and window close use standard unsaved-change protection.

## [0.15.3] - 2026-07-15

### Added

- Client records now include an optional street address field.
- Street addresses appear in client creation, editing, save confirmation, list location, record details, invoice Bill To, and exported PDFs.

### Database

- Added migration `0013_client_address.sql` for client street addresses.

## [0.15.2] - 2026-07-15

### Fixed

- Replaced the decorative ticket workspace labels with real clickable navigation buttons.

### Added

- Ticket tabs now open Tasks, client Configurations, Products, Activities, Time, and Expenses destinations.
- Ticket tabs include active, hover, count, overflow, and dark-mode states.

## [0.15.1] - 2026-07-15

### Changed

- Helpdesk text search now searches globally across all tickets and temporarily ignores company, status, and closed-ticket filters.
- Clearing the search restores the selected helpdesk filters.
- Ticket search now also matches contact email addresses.

## [0.15.0] - 2026-07-15

### Added

- New estimates use the same full-screen line-item workspace as invoices.
- Estimates support catalog items, one-time items, subscription references, totals, notes, and custom fields.
- Any invoice can be converted into an estimate, including invoices created without an estimate.
- An invoice created from an estimate can be converted back, restoring that estimate to draft status.

### Changed

- Estimate-to-invoice conversion now preserves individual line items and their catalog or subscription references.

### Database

- Added migration `0012_estimate_items.sql` for structured estimate line items.

## [0.14.4] - 2026-07-15

### Changed

- Dark mode now uses one consistent midnight, slate, and cyan palette across the workspace.
- Panels, tables, forms, tabs, statuses, modals, client records, and ticket screens have coordinated dark contrast.
- Hover, alternating-row, placeholder, and muted-text colors were refined to avoid clashes.
- Printable invoice paper remains white for accurate PDF and print output.

## [0.14.3] - 2026-07-15

### Fixed

- Inactive client record tabs remain visible when hovered.
- Client tab hover colors now use a readable Kindred blue treatment in light and dark modes.

## [0.14.2] - 2026-07-15

### Changed

- The ticket workspace now uses a denser ConnectWise-inspired service-desk layout in the Kindred blue theme.
- Ticket summary, metrics, activity notes, time tracking, forms, and controls use compact operational panels.
- The ticket title remains prominent with tracked time and billable value cards directly beneath it.

## [0.14.1] - 2026-07-15

### Added

- Helpdesk tickets can be permanently deleted from within the ticket using an in-app confirmation.
- The ticket list includes a Show closed checkbox.

### Changed

- Closed tickets are hidden from the helpdesk list by default.
- Deleting a ticket removes its notes and time entries while preserving linked expenses as unassigned expenses.

## [0.14.0] - 2026-07-15

### Added

- Client records now have dedicated Client, Billing, Assets & Accounts, Tickets, Invoices, and Quotes tabs.
- Client ticket history includes contact, status, billing method, and tracked time.

### Changed

- Assets and secure accounts are grouped into one client documentation area.
- Invoices and quotes have focused client views with direct creation actions.

## [0.13.3] - 2026-07-15

### Fixed

- Workspace loading now remains backward compatible while invoice-reference migration `0011` is pending.
- Missing new invoice-item columns no longer prevent the entire workspace from opening.

## [0.13.2] - 2026-07-15

### Added

- Contacts can be created directly from the global Contacts directory.
- Contact creation requires selecting an existing client from a dropdown.

## [0.13.1] - 2026-07-15

### Changed

- Rebuilt the loading screen with the CRM's dark navy and cyan-blue palette.
- Added the official Kindred Innovia logo, wordmark, tagline, and branded loading indicator.
- Updated the protected-workspace error background to match the new UI.

## [0.13.0] - 2026-07-15

### Added

- Active subscriptions can be selected as linked invoice line items.
- Subscription invoice references default to quantity 1 and `$0.00` and remain non-billable.
- Invoice line items persist their catalog-item or subscription source reference.

### Changed

- Subscription-backed ticket billing is explicitly presented as a zero-dollar covered service.

### Security

- The API verifies referenced subscriptions belong to the invoice client and prevents changing their rate above zero.

### Fixed

- Removed a stray non-SQL token from the historical invoice-items migration so clean database setup succeeds.

## [0.12.1] - 2026-07-15

### Added

- Payment records can be edited through an in-app modal.
- Payment records can be permanently deleted after an in-app confirmation.

### Security

- Payment updates and deletions are workspace scoped.
- Edited payment amounts cannot exceed the invoice total after accounting for other payments.

## [0.12.0] - 2026-07-15

### Added

- Global Contacts menu and directory.
- Contact search and client-company filtering.
- Contact preview columns for client, name, email, phone, title, and authorization status.
- Client names in the directory open the associated full client record.

## [0.11.6] - 2026-07-15

### Added

- Ticket creation can create a new contact for the selected client without leaving the ticket modal.
- Newly created contacts are automatically selected for the ticket.

## [0.11.5] - 2026-07-15

### Changed

- New tickets now require a saved contact belonging to the selected client company.
- Removed one-time contact name and email fields from ticket creation.
- Ticket API validation rejects missing or cross-company contact references.

## [0.11.4] - 2026-07-15

### Changed

- Replaced the temporary CRM initials with the official Kindred Innovia heart/tree logo from the public website.
- Updated the sidebar wordmark to Kindred Innovia and Careful Technology.

## [0.11.3] - 2026-07-15

### Changed

- Replaced the remaining gray-green application bars with a consistent dark navy blue.
- Active navigation and highlighted controls use the lighter Kindred cyan-blue.

## [0.11.2] - 2026-07-15

### Changed

- Removed the redundant identity bar from the application shell.
- Verified identity details and logout remain available under Settings.

## [0.11.1] - 2026-07-15

### Changed

- Item company fields now use a dropdown of existing client companies instead of free-text entry.
- The invoice inline catalog-item creator uses the same company dropdown.

## [0.11.0] - 2026-07-15

### Added

- Client contact records with name, email, phone, title, and authorized-user status.
- Saved client contacts can be selected when creating helpdesk tickets.
- Client assets for computers, servers, network devices, printers, mobile devices, and other equipment.
- Encrypted client accounts with password reveal auditing and server-generated TOTP MFA codes.
- Client record pencil editor with an in-app review and save-confirmation modal.
- Version label in the application sidebar and automated release-history enforcement.

### Changed

- Invoice Additional, Notes, and Payments tabs are interactive.
- Invoice PDF export downloads a generated invoice PDF instead of opening browser print preview.
- Record screens retain the global side navigation.
- Application interface uses the Kindred Innovia theme and 80% visual scale.

### Security

- Credential fields are encrypted with AES-256-GCM using a Worker-only secret.
- Credential and MFA reveals are logged to a workspace audit table.
- Native browser dialogs were removed in favor of controlled in-app modals.

## Earlier development history

- `9ec99fb` App-based confirmation dialogs.
- `7668a11` Client record editing.
- `9b607eb` Client contacts and ticket integration.
- `06cc81d` Direct invoice PDF generation.
- `2b8e226` Secure client assets and accounts.
- `0cc6dfc` Interactive invoice detail tabs.
- `7043e67` Helpdesk ticketing module.
- `029339b` Ticket-linked expenses.
- `9eb01e9` Editable invoice catalog items.
