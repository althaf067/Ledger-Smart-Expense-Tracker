# Ledger — Smart Expense Tracker

A fully offline, single-file personal finance tracker with a dark editorial UI. No frameworks, no backend, no install. Just open and use.

---

## ✦ Features

| Feature | Details |
|---|---|
| **Dashboard** | Balance, income, expense summary + recent transactions |
| **Transactions** | Full history with category/type filters |
| **Analytics** | 6-month spending bar chart, category distribution |
| **Budgets** | Set per-category monthly limits with live progress bars |
| **Settings** | Custom currency symbol, income target, CSV export |
| **Persistence** | Data saved to `localStorage` — survives page refresh |
| **Responsive** | Works on desktop and mobile |

---

## 🚀 How to Run

### Option 1 — Double-click (Simplest)

```
1. Download  expense-tracker.html
2. Double-click the file
3. It opens in your browser — done!
```

> Works on Windows, macOS, and Linux. No installation needed.

---

### Option 2 — VS Code Live Server

If you want auto-reload while editing:

```bash
# 1. Install VS Code  →  https://code.visualstudio.com
# 2. Install the "Live Server" extension (by Ritwick Dey)
# 3. Open expense-tracker.html in VS Code
# 4. Right-click the file → "Open with Live Server"
```

Your browser opens at `http://127.0.0.1:5500/expense-tracker.html`.

---

### Option 3 — Python HTTP Server

```bash
# Navigate to the folder containing the file
cd /path/to/folder

# Python 3
python3 -m http.server 8080

# Then open in browser:
# http://localhost:8080/expense-tracker.html
```

---

### Option 4 — Node.js HTTP Server

```bash
# Install serve globally (one-time)
npm install -g serve

# Run from the folder
serve .

# Open the URL shown in terminal (usually http://localhost:3000)
```

---

## 📖 Usage Guide

### Adding a Transaction
1. Click **+ Add Entry** (top right)
2. Choose **Expense** or **Income**
3. Fill in description, amount, date, category
4. Click **Add Transaction**

### Filtering Transactions
- Go to **Transactions** view
- Click any chip: `All`, `Income`, `Expenses`, or a category name

### Setting Budgets
- Go to **Budgets** view
- Edit the amount next to each category
- The sidebar footer shows your total monthly budget usage

### Exporting Data
- Go to **Settings** → click **↓ Export CSV**
- Opens a download of all transactions as `ledger-export.csv`

### Changing Currency
- Go to **Settings** → change the currency symbol (e.g. `$`, `€`, `£`)
- Click **Save Preferences**

---

## 🗂 Project Structure

```
expense-tracker.html      ← The entire app (HTML + CSS + JS)
README.md                 ← This file
```

Everything lives in one file:
- **HTML** — layout and markup
- **CSS** — dark editorial theme with CSS variables
- **JavaScript** — state management, rendering, localStorage persistence

---

## 🖥 Browser Compatibility

| Browser | Status |
|---|---|
| Chrome 90+ | ✅ Full support |
| Firefox 88+ | ✅ Full support |
| Safari 14+ | ✅ Full support |
| Edge 90+ | ✅ Full support |

> Requires a modern browser with `localStorage` support (all current browsers).

---

## 🎨 Design Highlights

- **Typography** — Playfair Display (serif display) + DM Mono (data) + DM Sans (body)
- **Color palette** — Ink black bg, warm gold accent (`#c8a96e`), semantic green/red
- **Grain overlay** — SVG noise texture for tactile depth
- **Animations** — View fade-in, budget bar transitions, modal scale entrance

---

## 📦 No Dependencies

- Zero npm packages
- Zero CDN scripts
- Only **Google Fonts** (loaded from `fonts.googleapis.com`)
- Can be made fully offline by removing the font link (falls back to system serif/mono)

---

## 🔒 Privacy

All data is stored **only in your browser's `localStorage`**. Nothing is sent to any server.

---

## 📄 License

MIT — free to use, modify, and distribute.
