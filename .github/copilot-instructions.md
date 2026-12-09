# Copilot instructions — Procurement WMS

Read this before every change in this repository.

## Ground rules (read first)
- **Never modify or deploy production code without explicit user approval.** Work on a separate branch and present the changes for review (Pull Request) before merging into `master`.
- **Make only the requested changes.** Do not refactor unrelated code, rename existing functions, or modify working features unless explicitly instructed. A small change can break Inventory, Receiving or Next POs.

## What this repo is
A warehouse and procurement web app for two plants: **NJ** (Carlstadt) and **GA** (Atlanta).
It is made of static HTML files, each one self-contained (markup, CSS and JS in the same file).
There is no build step and no framework. The `master` branch deploys automatically
(Azure Static Web Apps workflow in `.github/workflows`), so **every commit to master goes live**.

| File | What it does |
|---|---|
| `index.html` | Main app: plant picker, warehouse map and counts, Items, Stats, Daily Plan, Log, ✅ Check (Today's check + count check), Receiving of Yooz POs (reports, BOL photos/PDF), sync. It also computes the reorder engine (`reorderRows`). |
| `reorder.html` | Next POs screen. It runs inside an iframe of `index.html` and gets its data from it by `postMessage`. It never reads SharePoint by itself. |
| `batch.html` | Batch sheets (meat blocks, RM codes, suppliers, lbs) and the Excel export. |
| `waste.html` | Waste log. |

## How the data works
- Each device keeps its data in `localStorage` (keys start with `wms_`, `reo_`, `batch_`, `waste_`).
  Don't rename existing keys, because devices in the field would lose their data. If a structure has to change, migrate the old one.
- Shared data goes through **Power Automate flows** (HTTP triggers) to SharePoint.
  Their URLs are constants in the HTML (`*_FLOW_URL`, `*_URL`).
  - Treat those URLs like passwords: never print them, log them, copy them into other files, or change them.
  - Don't add a new flow unless the owner provides its URL.
  - The CSP `connect-src` only allows the Power Platform domain. Don't widen it.
- Data sources: Yooz POs (Databricks, through a flow), the DM planning sheet, the PO Tracker, the Daily Production Plan, Power BI usage, and the BOL folders in SharePoint.
  These files belong to other teams. **The app only reads them and never writes to them.**
- The flows must run on the service account, not on a personal account.

## Business rules (don't break them)
1. **The morning count is the truth.** Calculations start from the last saved morning count.
2. **The app never creates POs, sends emails or posts to Teams by itself.** It can only open a draft or copy text for a person to send.
3. **No credentials, API keys or tokens in the HTML**, ever.
4. **Deleting anything needs the PIN.** The PIN is typed inside the app's own window (no `prompt()`/`confirm()`, because they fail on iOS).
5. **The production plan:** the boxes for an Inv Date are used on the working day *before* it.
6. **Minimum stock for boxes:** max(1 pallet, N days of usual use). N comes from Settings (defaults A1 / B2 / C2).
7. **Space levels:** 🟢 under 70% · 🟡 70–85% · 🟠 85–95% · 🔴 95% or more. Free floor spots count as half.
8. **PLAS labels:** when an item ending in `-PLAS-N` has a paper twin, it is not ordered separately.
9. **Today's check** (`tcRun()` / `window.wmsTodaysCheck`) is read-only and returns JSON, so a future agent can read it. Keep that output stable.
10. **Use of count-based items** (film, patty paper, stretch wrap, bags…): only the mornings where the count **went down** are use →
    sum of the drops ÷ the working days of those drops. Same or higher = a delivery → left out. A drop over 3× the usual (median) = counting error → left out.
11. **Boxes on a day without a count:** last count − real use from the loaded Power BI file (days it covers) − plan (other days) + received.
12. **Lead time:** an item far slower than its supplier (over 3× and 14+ days more) is an old PO left open → use the supplier's usual days and say so on the card. A lead time set by hand always wins.
13. **Same-use items** (`SAME_USE`, e.g. tape M1500 / M1150): if both together last past lead time + 2 weeks, no order for either.
14. **BOL PDFs:** one PDF per receiving report — saving again replaces the older one. Files uploaded by hand (any other name) are never deleted by the app.
15. **Batch:** each meat box stays on its own line (same RM from another lot/PO is never merged), in the card and the Excel.

## Code style
- Keep the existing style: compact JS and template strings, all in the same file.
- **Comments are impersonal:** they state the rule or the reason, with no names and no dates
  (good: `// boxes for an Inv Date are used the day before`; bad: `// Nov 18 (someone): ...`).
  Keep them short. Don't leave changelog comments or dead code.
- **Every change bumps the version of the file:** `APP_VERSION` in index (`YYYY.MM.DD` plus a letter, e.g. `2026.12.08b`) and the version string in the other files.
- User-facing text is in **English**, short and friendly.
- **Mobile-first:** inputs at 16px on touch screens (so iOS doesn't zoom), tap targets of 40px or more, and no hover-only actions.
  The look is iOS style: rounded cards, light and dark themes.
- Before using a function, check that it exists. Remove dead code only when asked.
- **Search boxes:** never rebuild the input while typing — update only the results (rebuilding it resets the iPad keyboard to letters).

## Before you say a change is done
1. Every `<script>` must parse (no syntax errors).
2. Open the page and check the console for errors at three sizes:
   **phone 390×844 (touch), tablet 820×1180 (touch) and PC 1440×900.**
   Test the screen you changed, plus the iOS keyboard case if there are inputs.
3. Test with fake data in `localStorage`, never with live flows.
4. Show the diff. Write a **short commit message in English**, with no co-author or session lines.
5. Prefer a Pull Request over committing straight to `master`.
