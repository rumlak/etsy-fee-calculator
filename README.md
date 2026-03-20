# Etsy Fee Calculator

A free, offline tool for Etsy sellers to calculate fees, understand their true profit, and figure out the real cost of a 3D print job — all in one place. No account, no internet connection required, no data ever leaves your computer.

---

## What It Does

The calculator has two main tools that work together:

**Etsy Fee Calculator** — Enter your item price, shipping, and costs. The calculator instantly shows you every Etsy fee broken down, your payout, and your actual profit. No more guessing whether a sale is worth it.

**Print Cost Calculator** — Enter your print time, filament used, labor, and any extra components. The calculator figures out exactly what each job costs you per unit and for the whole batch. When you're done, it can automatically fill in the Etsy tab so your fees calculate against real numbers.

---

## Getting Started

1. **Download** `etsy-calculator.html` to your computer
2. **Double-click** the file — it opens in your web browser (Chrome, Firefox, Edge, Safari all work)
3. That's it. No installation, no account, no internet needed

The file works completely on its own. You can save it to a USB drive, share it with a friend, or keep it in a folder on your desktop.

---

## The Etsy Fee Calculator

### Filling In Your Numbers

**What You Charge (top section)**

| Field | What to enter |
| --- | --- |
| Item Price | The price you list the item for |
| Shipping Charged | What you charge the buyer for shipping |
| Sales Tax | Tax collected from the buyer (if applicable) |
| Gift Wrap | Any gift wrap fee you charge |

**Fee Settings (middle section)**

These are pre-filled with Etsy's standard rates and rarely need to change. If Etsy updates their fees, you can adjust them here.

- **Listing Fee** — Etsy charges $0.20 per listing (default)
- **Transaction Fee** — Etsy's percentage cut of your sale (default 6.5%)
- **Payment Processing** — The credit card processing fee (default 3% + $0.25)
- **Offsite Ads** — Check this box if Etsy ran an offsite ad for your sale. Enter 12% or 15% depending on your shop's annual revenue
- **Currency Conversion** — Only applies if your bank account is in a different currency than your shop

**What You Spend (bottom section)**

| Field | What to enter |
| --- | --- |
| Cost Per Unit | What the materials cost you to make one item |
| Qty Sold | How many units this sale covers |
| Actual Shipping Cost | What you actually paid to ship it |
| Packaging | Boxes, tape, tissue paper, etc. |

### Reading Your Results

The right side updates live as you type. The big number at the top is your **profit**. Green means you made money; red means you lost money on the sale.

- **Effective Fee Rate** — the total percentage Etsy takes out of the buyer's payment. When Offsite Ads is on, you'll see the rate both with and without ads so you can compare
- **Fee Breakdown** — every individual fee itemized so you know exactly where your money goes
- **What You Keep** — your payout from Etsy after all fees
- **What You Spend** — your costs, so you can see true profit vs. just payout

### Saving / Printing a Report

Click **Print / Save PDF** to get a clean, formatted one-page report. This is useful for record-keeping, taxes, or sharing with a business partner. The web interface disappears and only the report is printed.

### Reset to Example

Click **Reset to Defaults** to load a sample "Articulated Dragon Print" scenario — a good way to see how everything works together before entering your own numbers.

---

## The Print Cost Calculator

This tab helps you figure out what a 3D print job actually costs you before you decide what to charge.

> **Important:** All quantities you enter are for the **entire job**, not per item. If you're printing 8 pieces, enter the total filament used for all 8, the total print time for all 8, etc. The calculator divides by quantity automatically to get the per-unit cost.

### Job Details

- **Job Title** — Give the job a name (e.g. "Dragon Print — 8 units"). This syncs to the Etsy tab
- **Description / URL** — Optional notes for your own reference

### Print Details

- **Total Print Time** — Enter as `h:mm` (e.g. `2:30` for 2 hours 30 minutes, or `0:45` for 45 minutes). This is the total time the printer ran for the whole job
- **Total Labor Time** — Time you personally spent: designing, setting up, post-processing, packaging. Same `h:mm` format
- **Quantity** — How many finished units this job produces

### Filament Materials

Click **+ Add Filament** to add a filament type. For each row:

| Field | What to enter |
| --- | --- |
| Name | e.g. "PLA Black", "PETG Clear" |
| Model g | Grams used in the actual printed model |
| Waste g | Grams used for supports, purge, failed test pieces |
| $/kg | What you paid per kilogram for this filament |

The row automatically calculates the total grams and cost. Add as many filament types as your print uses.

### Additional Components

Click **+ Add Component** to add anything that goes into the finished product beyond filament — magnets, inserts, hardware, paint, etc.

| Field | What to enter |
| --- | --- |
| Name | e.g. "6mm magnets (x4)" |
| Unit $ | Cost of that component for the whole job |
| Qty | How many of that component per the whole job |

### Reading Your Print Results

The right side shows a full cost breakdown:

- **Per Unit** — what each individual piece costs you
- **Total Job** — the cost for the entire print run

The breakdown covers electricity, filament, labor, and components separately so you can see where your money goes. The material summary at the bottom shows total filament weight and total material spend.

### Syncing to the Etsy Tab

After you enter your print details, the Etsy Fee Calculator tab automatically updates with:
- Your job title → product name
- Your cost per unit → material cost

Fields that have been filled in this way show a **blue left border**. The Etsy tab button shows a green **● Synced** badge. From there, set your item price in the Etsy tab and see exactly what profit you'll make.

If you type directly into a synced field in the Etsy tab, the sync indicator clears for that field and your manual value is used instead.

---

## Settings

Click the **⚙ Settings** button (top right of the header) to customize the calculator for your shop.

### Branding

These control how your shop name appears on printed reports.

| Setting | Default | What it does |
| --- | --- | --- |
| Shop / Company Name | Your Creations | Appears in the report header and footer |
| Tagline | Etsy Fee Calculator | Subtitle under your shop name |
| Product Type | Functional 3D Printed Product | Description line on the print report |
| Brand Icon | YC | 2–4 character icon shown in the header |

### Print Cost Rates

| Setting | Default | What it does |
| --- | --- | --- |
| Electricity $/kWh | $0.13 | Your electricity rate (check your power bill) |
| Printer Avg Watts | 150 | Your printer's average power draw while printing |
| Labor Rate $/hr | $20 | What you value your time at per hour |

These settings are saved automatically and will still be there the next time you open the file.

---

## Tips

- **Check your electricity rate** in Settings — rates vary a lot by location and it makes a real difference on long prints
- **Include waste filament** — supports and skirts add up, especially on complex models
- **Don't forget packaging** in the Etsy tab — boxes and tissue paper eat into profit on lower-priced items
- **Use the Offsite Ads checkbox** — if Etsy promoted the sale, you owe a larger fee. The effective rate badge will show you both rates side by side

---

## Privacy & Safety

This tool is safe to download and share. Here's exactly what it does and doesn't do:

**What it does NOT do:**
- Send any of your data anywhere — no servers, no cloud, no analytics
- Require an internet connection to work
- Store your financial numbers anywhere (only your rate preferences and branding are saved)
- Contain any hidden scripts, trackers, or third-party code

**What it does do:**
- Save your rate settings (electricity cost, labor rate, etc.) and branding preferences in your browser's local storage — this is stored only on your own computer and never transmitted
- Load two fonts (Space Mono and DM Sans) from Google Fonts the first time you open it, if you're connected to the internet. This is a standard, read-only request for font files — no data about your calculations is sent to Google. The calculator works fine without internet; it will just fall back to your system's default fonts

The file has been reviewed and contains no obfuscated code, no form submissions, no external requests beyond the font load, and no code injection risks. Everything is plain, readable HTML and JavaScript that you or anyone technically inclined can inspect by opening the file in a text editor.

---

## Version

Current version: **1.0.0**
