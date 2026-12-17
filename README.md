# Medix ERP — Pharmacy Management & POS System

**Medix ERP** is a desktop pharmacy management and point-of-sale (POS) system built for day-to-day pharmacy operations: fast selling at the counter, FEFO-based inventory, expiry and low-stock alerts, purchasing, shifts, returns, expenses, and profit reporting — with full **Arabic RTL / English** support.

> **Download:** The Windows installer (`Medix ERP Setup 1.0.0.exe`) will be published in this repository's **Releases** section. See [Download & Installation](#download--installation) below.

---

## Features

### Fast POS & Barcode
- Keyboard-first point of sale with **F2 / F9** shortcuts for rapid checkout
- Barcode scanning for quick product lookup
- Flexible selling units: **Box / Strip / Pill**
- **FEFO** (First-Expired, First-Out) stock deduction so the nearest-expiry batch sells first
- **Hold / Restore** invoices — park a sale and resume it later
- **80mm thermal** receipt printing

### Smart Alternatives
- Suggests alternatives with the **same active ingredient** when a product is unavailable, helping pharmacists offer a suitable substitute at the counter

### Expiry Radar & Low Stock
- **Expiry Radar** to surface products approaching their expiry date before they become a loss
- **Low-stock alerts** so fast-moving items are reordered in time

### Inventory & Purchases
- Batch- and expiry-aware inventory tracking
- **CSV / Excel** import for products and stock data
- Purchase invoices with **supplier balances** tracking

### Operations & Reporting
- **Shifts** management for cashier sessions
- **Returns** handling
- **Expenses** tracking
- **Profit dashboard** for a clear view of business performance
- **SQL backup** to protect pharmacy data

### Licensing & Language
- **Offline licensing** with keys in the format `MEDIX-YYYYMMDD-XXXXXXXX` — no internet connection required for activation
- Bilingual interface: **Arabic (RTL)** and **English**

---

## Tech Stack

| Layer | Technology |
| --- | --- |
| Backend API | **ASP.NET Core 10 Web API** (`PharmacyPOS.API`) |
| Data access | **Entity Framework Core** |
| Database | **SQL Server** |
| Frontend | **React + TypeScript + Tailwind CSS** (`pharmacy-erp-ui`) |
| Desktop shell | **Electron** |
| Installer | **Windows NSIS** installer — `Medix ERP Setup 1.0.0.exe` |

---

## Architecture

```text
┌─────────────────────────────────────────────┐
│  Desktop App (Electron)                     │
│  pharmacy-erp-ui — React + TypeScript       │
│  + Tailwind CSS  (Arabic RTL / English)     │
└──────────────────┬──────────────────────────┘
                   │  HTTP / REST
┌──────────────────▼──────────────────────────┐
│  PharmacyPOS.API                            │
│  ASP.NET Core 10 Web API                    │
│  Entity Framework Core                      │
└──────────────────┬──────────────────────────┘
                   │
┌──────────────────▼──────────────────────────┐
│  SQL Server                                 │
│  Products · Batches · Sales · Purchases     │
│  Shifts · Returns · Expenses · Suppliers    │
└─────────────────────────────────────────────┘
```

- **`PharmacyPOS.API`** — the ASP.NET Core 10 Web API handling business logic (POS, FEFO deduction, alternatives, expiry/low-stock checks, shifts, returns, expenses, profit reporting, licensing, and SQL backup) over EF Core and SQL Server.
- **`pharmacy-erp-ui`** — the React + TypeScript + Tailwind CSS interface, packaged as a Windows desktop application with Electron and distributed through an NSIS installer.

---

## Download & Installation

### For pharmacy users (Windows)

1. Go to this repository's **Releases** section: <https://github.com/amrhany121/Medix-ERP/releases>
2. Download **`Medix ERP Setup 1.0.0.exe`** *(installer release coming soon — the setup file will be uploaded there)*.
3. Run the installer and follow the setup wizard.
4. Launch **Medix ERP**, then activate it with your offline license key (`MEDIX-YYYYMMDD-XXXXXXXX`).

> **Note:** The installer download is a placeholder for now. This section will link directly to the published release once the setup file is uploaded.

### For developers

Prerequisites: .NET 10 SDK, Node.js, and SQL Server.

```bash
# Backend — PharmacyPOS.API (ASP.NET Core 10 Web API)
# Configure the SQL Server connection string, then run the API.

# Frontend — pharmacy-erp-ui (React + TypeScript + Tailwind + Electron)
# Install dependencies and start the desktop app in development mode.
```

Detailed developer setup steps will be added as the source layout is published.

---

## Screenshots

*Screenshots of the POS, inventory, expiry radar, and profit dashboard will be added here.*

---

## License

Medix ERP is distributed under an offline license-key model (`MEDIX-YYYYMMDD-XXXXXXXX`). Contact the author for licensing and deployment inquiries.

---

**Medix ERP** — built by [Amr Hany](https://github.com/amrhany121) for modern pharmacies: sell faster, waste less on expiry, and keep full control of stock, suppliers, and profit.
