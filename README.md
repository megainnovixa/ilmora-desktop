# Ilmora — School Management Software (Desktop)

**Complete, offline school management for Windows** — admissions, fees, attendance, exams, payroll, accounting and inventory in one native desktop application. No internet needed, no monthly server costs: your data stays on your own computer.

Built for Pakistani schools: PKR amounts, multi-campus support, printable fee vouchers & receipts, payslips, and staff PCs that connect to one Admin PC over your school's own network (wire or Wi-Fi) and keep working even when the Admin PC is off — data syncs automatically when it comes back.

---

## Download

➡️ **[Download the latest version from Releases](../../releases/latest)** — one setup file: `Ilmora-Setup-v9.4.exe`. Run it, follow the short wizard, and Ilmora is installed with a Desktop shortcut (uninstall any time from Windows Settings → Apps).

🐧 **Linux (Ubuntu waghera):** usi Release se `Ilmora-Linux-v9.4.tar.gz` download karein, extract karke `install.sh` chalayen — Ilmora apps menu me aa jayega. Wahi database format hai: Windows wala `data` folder copy karke Linux par bhi khul jata hai, aur wahi license key dono par chalti hai.

- **Free 3-day trial** on first run — full features, no card required.
- After the trial, a license key unlocks the software. Keys are issued for your PC — the activation screen shows your machine code; send it to the developer (contact below) to get your key.
- Your data is never deleted or locked away: even with an expired license, the activation screen lets you take a full data backup/export.

**Updating:** open **About → Update Check** inside the software. Ilmora finds the new version here on GitHub, verifies the download (SHA-256), installs it silently and reopens — your data, users and license are never touched. Update the Admin PC and all staff PCs to the same version.

---

## Screenshots

**Login**

![Login](screenshots/login.png)

**Dashboard**

![Dashboard](screenshots/dashboard.png)

**Students**

![Students](screenshots/students.png)

**Employees**

![Employees](screenshots/employees.png)

**Fee Counter**

![Fee Counter](screenshots/fee-counter.png)

**Payroll**

![Payroll](screenshots/payroll.png)

**Attendance**

![Attendance](screenshots/attendance.png)

**Stock / Inventory**

![Stock](screenshots/stock.png)

---

## What it does

- **Admissions & Students** — student records, admissions, parents/guardians, CSV import, class promotion
- **Fees** — fee types & class mappings, monthly voucher generation, fee counter, concessions, write-offs, daily closing, defaulter lists, printed vouchers & receipts with barcode
- **Academics** — classes & subjects, timetable, student & staff attendance, exams & results, report cards, online class links
- **HR & Payroll** — employees, salary setup, income-tax slabs, payroll runs, advances & loans, leave management, biometric devices & shifts, printed payslips
- **Accounting** — chart of accounts, vouchers (double-entry), banking & cheque tracking, bank reconciliation, petty cash, financial years & locks, trial balance / income statement / financial position
- **Inventory & Procurement** — suppliers, purchase orders, stock issue/return, stock counts, donations, disposals
- **Multi-campus** — campuses, per-user campus restriction, CEO overview across campuses
- **Admin & Control** — user accounts with roles (Admin / Principal / Accountant / Teacher), audit trail, backup & restore, announcements, website enquiries

## How the PCs connect

- One **Admin PC** holds the data; **staff PCs** (accounts office, reception) connect over your local network — or over the internet via a private network such as Tailscale.
- Staff PCs work **offline-first**: after first setup they run fully on their own; when the Admin PC is available, changes sync automatically in both directions.
- Connections are **encrypted (TLS)** and each staff PC verifies the Admin PC's identity code before exchanging data.

## Security highlights

- Passwords stored with bcrypt; automatic lockout after repeated failed logins
- Role-based permissions enforced inside the software (not just hidden menus) — a teacher account cannot open admin functions
- Encrypted, identity-verified connection between staff PCs and the Admin PC
- Offline license keys are cryptographically signed — keys cannot be forged
- Full audit trail of important actions; backup & restore built in

## Requirements

- Windows 10/11 (64-bit)
- No internet needed to run — internet is used only when you check for updates

---

## Developer

**Hassan Chand** — Megainnovixa
Support: hassanrazzaqoffical@gmail.com · +92 324 3791034 (Mon–Sat, 9am–9pm PKT)

*Ilmora Desktop is commercial software. This repository hosts the product information and official downloads; the source code is proprietary and not published here.*
