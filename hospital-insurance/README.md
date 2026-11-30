# Hospital Insurance Desk

A single-file, offline web app for a hospital's insurance / TPA desk. Open `index.html` in any modern browser — no installation or server needed.

## Modules

- **MOUs & Insurers** – insurer / TPA / government-scheme register with MOU number, start & expiry dates, contacts, default discount and payment terms. Renewal reminders appear on every screen once an MOU is inside its reminder window (red after expiry), with a badge on the tab, optional desktop notifications, and a downloadable `.ics` calendar reminder. **Renew** keeps a renewal history.
- **Pricing**
  - *Hospital tariff* – rooms/beds, ICU, consultations, procedures, packages, lab, radiology, OT.
  - *Rates by insurer* – a separate rate card for each insurer showing hospital rate vs insurer rate and the difference. Rates default to the MOU discount; any item can be overridden with the agreed MOU rate.
  - *Compare all insurers* – hospital rate alongside every insurer's rate.
- **Patients & Claims** – patient entry with insurance company and insurance ID number, then:
  - Pre-authorization: number, date, time, amount requested, amount approved, status, enhancement
  - Final bill, final approved amount and date
  - Settlement: amount settled, date, UTR, TDS, deduction reasons (short-payment is calculated)
  - Rejection: date, stage, reason, letter no., amount, appeal status and remarks
- **Dashboard** – KPIs, insurer-wise billed / approved / settled / outstanding / rejected, recent claims.
- **Settings & Backup** – hospital name, currency, number format, JSON backup / restore, CSV exports, sample data.

## Data

Data is saved in the browser's local storage on that computer only. Use **Export backup** regularly, and **Import backup** to move data to another computer.
