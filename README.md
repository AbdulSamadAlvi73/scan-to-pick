<div align="center">

<img src=".github/logo.svg" alt="Scan-to-Pick logo" width="120" height="120" />

# Scan-to-Pick

**A mobile warehouse picking app. Scan the barcode, pick the item, move on.**

![Next.js](https://img.shields.io/badge/Next.js_14-0f172a?style=flat-square&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178c6?style=flat-square&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0ea5e9?style=flat-square&logo=tailwindcss&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2ead33?style=flat-square&logo=playwright&logoColor=white)

</div>

## About

Scan-to-Pick walks a warehouse picker through an order batch one line at a time. It works with handheld barcode scanners and phone cameras, checks every scan against the expected product, and saves progress in PostgreSQL, so a page refresh never loses work.

## Features

- **One line at a time.** Shelf code, product and quantity in large type, readable at arm's length.
- **Always ready to scan.** The scan field keeps focus and accepts a hardware scanner, a keyboard or the phone camera.
- **Wrong barcode protection.** A clear error and a buzz, and the picked count stays unchanged.
- **Not found on the shelf?** Move the line to another location that has stock.
- **No over-picking.** Every scan is an atomic database update, so double scans count once.
- **Made for small screens.** Designed for a 360px phone.

## Getting started

You need Node.js 18.17 or newer and a PostgreSQL database.

```bash
git clone https://github.com/AbdulSamadAlvi73/scan-to-pick.git
cd scan-to-pick
npm install
cp .env.example .env.local    # then add your PostgreSQL connection string
npm run db:setup              # create the tables
npm run db:seed               # load the demo batch
npm run dev
```

Open [localhost:3000](http://localhost:3000) for the picker and [localhost:3000/barcodes](http://localhost:3000/barcodes) for a sheet of test barcodes to scan.

Run the 10 automated tests with `npm test`.

---

<div align="center">

Built by [Abdul Samad Alvi](https://github.com/AbdulSamadAlvi73), founder of [Cybrix](https://cybrixpk.com)

[GitHub](https://github.com/AbdulSamadAlvi73) · [LinkedIn](https://www.linkedin.com/in/abdulsamadalvi/)

</div>
