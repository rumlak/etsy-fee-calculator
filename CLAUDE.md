# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a single-file web application — `etsy-calculator.html` — for Etsy sellers to calculate fees, profit margins, and 3D print job costs. No build process, no dependencies, no server required.

**To run:** Open `etsy-calculator.html` directly in a browser.

## Architecture

The entire application lives in one HTML file with three embedded layers:

- **CSS** — Dark theme, two-panel responsive grid (left: inputs, right: live results), plus hidden print report styles
- **HTML** — Two-tab layout (Etsy Fee Calculator + Print Cost Calculator), a hidden `div.print-report` for PDF export, and a Settings modal
- **JavaScript** — All logic is in a single `<script>` block at the bottom

### Tab Structure

```html
<div class="tab-bar">          — sticky tab navigation
<div id="content-etsy">        — Etsy Fee Calculator tab (default/first)
<div id="content-print">       — Print Cost Calculator tab
<div id="printReport">         — hidden print/PDF report (outside both tabs)
<div id="settingsOverlay">     — Settings modal
```

### Data Flow — Etsy Tab

```text
User input (any input/change event)
  → update()
    → calculate()         — returns all computed financial values as an object
    → updatePrintReport() — syncs the hidden print-friendly div
    → DOM updates via set(id, val) / setClass() helpers
```

### Data Flow — Print Cost Tab

```text
User input (any input/change event)
  → printUpdate()
    → printCalc()         — returns per-unit and job-total cost breakdown
    → DOM updates
    → syncToEtsy()        — pushes title → #productName, cost/unit → #itemCost
      → update()          — recalculates Etsy fees with new values
```

### Key Functions

| Function | Role |
| --- | --- |
| `calculate()` | Core Etsy business logic — computes all fees and profit; returns result object |
| `update()` | Triggered on every Etsy input change; calls calculate() and updates all DOM |
| `updatePrintReport()` | Populates the hidden print div from the same calculated values |
| `resetToDefaults()` | Loads example values (Articulated Dragon Print demo); also clears sync state |
| `runSelfTests()` | 8 assertion-based tests, auto-runs on `DOMContentLoaded`, logs to console |
| `printCalc()` | Core print cost logic — all inputs are **job totals**; per-unit = total ÷ qty |
| `printUpdate()` | Triggered on every print tab input change; calls printCalc() and updates DOM |
| `syncToEtsy(c, title)` | Pushes print results to Etsy tab inputs; shows blue sync indicators |
| `switchTab(tab)` | Shows/hides `.tab-content` divs and updates `.tab-btn` active state |
| `parseHHMM(str)` | Parses "h:mm" or decimal hour strings to a float |
| `addFilamentRow()` / `removeFilamentRow(btn)` | Dynamic filament row management |
| `addComponentRow()` / `removeComponentRow(btn)` | Dynamic component row management |
| `saveSettings()` / `loadSettings()` / `applySettings(s)` | Settings modal persistence |
| `saveRates()` / `loadRates()` | Print cost rates persistence |

### Helper utilities

- `n(id)` — reads a numeric input value
- `s(id)` — reads a string input value
- `fmt(v)` / `fmtFee(v)` / `pct(v)` — currency and percentage formatters
- `set(id, val)` — sets element `textContent`
- `setClass(el, add, remove)` — toggles CSS classes for profit/loss coloring

## Etsy Fee Calculation Logic

1. **Buyer total** = item price + shipping + gift wrap + sales tax
2. **Subtotal** = item price + shipping + gift wrap (no tax)
3. **Transaction fee** = subtotal × transactionPct
4. **Payment processing** = paymentBase × paymentPct + paymentFixed
   (`paymentBase` is either buyer total or subtotal depending on the "applies to" setting)
5. **Offsite ads** (optional) = buyer total × adsPct
6. **Currency conversion** (optional) = buyer total × currencyPct
7. **Payout** = buyer total − total fees
8. **Profit** = payout − (item cost × qty + actual shipping + packaging + sales tax remitted)
9. **Effective fee rate** — shown in badge; when offsite ads is on, displays both "w/ ads" and "w/o ads" rates

## Print Cost Calculation Logic

All inputs (print time, labor time, filament grams, component quantities) are **job totals**. Per-unit cost = job total ÷ qty.

1. **Electricity** = (watts / 1000) × print hours × $/kWh  *(job total)*
2. **Filament** = Σ (model g + waste g) × ($/kg ÷ 1000)  *(job total)*
3. **Labor** = labor hours × $/hr  *(job total)*
4. **Components** = Σ unit cost × qty  *(job total)*
5. **Total job cost** = electricity + filament + labor + components
6. **Cost per unit** (`subtotal`) = total job cost ÷ qty

Rates ($/kWh, printer watts, labor $/hr) are configured in the Settings modal and persisted via localStorage.

## Sync Between Tabs

When the Print tab calculates, it auto-syncs to the Etsy tab:

- Job title → `#productName`
- Cost per unit (`c.subtotal`) → `#itemCost`

Synced fields show a blue left border. The Etsy tab button shows a green "● Synced" badge. When the user manually edits a synced Etsy field, the sync indicator is cleared for that field.

## Settings Modal

Opened via the ⚙ button in the header. Persisted to `localStorage` key `etsy_calc_settings`.

| Field | ID | Drives |
| --- | --- | --- |
| Shop / Company Name | `cfg-shopName` | `#brand-name`, `.pr-shop`, `#pr-footer-shop` |
| Tagline | `cfg-tagline` | `#brand-sub` |
| Product Type | `cfg-productType` | `#pr-product-type` (print report sub-heading) |
| Brand Icon | `cfg-icon` | `#brand-icon` |
| Electricity $/kWh | `pc-kwh` | print cost calc |
| Printer Avg Watts | `pc-watts` | print cost calc |
| Labor Rate $/hr | `pc-labor` | print cost calc |

## localStorage Keys

- `etsy_calc_settings` — branding + print cost rates
- `etsy_calc_rates` — print cost rate values ($/kWh, watts, labor)

## Self-Tests

Tests run automatically on page load and log to the browser console. To run manually, open DevTools → Console and call `runSelfTests()`. A passing run logs `"✓ All self-tests passed"`.

## Print / PDF Export

The "Print / Save PDF" button calls `window.print()`. CSS `@media print` hides the web UI (including the tab bar) and reveals `div#printReport`, producing a formatted single-page report. The report header pulls from the same branding settings as the live UI.
