# Free Payslip Generator

Create professional payslips instantly in your browser — no sign-up, no server, no data sent anywhere.

## Live Demo

🔗 [https://puneet-mehta.github.io/free-payslip-generator](https://puneet-mehta.github.io/free-payslip-generator)

[![Free Payslip Generator](https://api.microlink.io?url=https://puneet-mehta.github.io/free-payslip-generator/&screenshot=true&meta=false&embed=screenshot.url)](https://puneet-mehta.github.io/free-payslip-generator/)

## Features

- **100% client-side** — all data stays in your browser, nothing is uploaded or stored
- **PDF download** — generates a clean, print-ready payslip PDF via the browser's native print dialog
- **Multi-currency support** — AED, USD, EUR, GBP, INR, SAR, and more
- **Company branding** — upload your company logo (up to 1MB)
- **Dynamic earnings & deductions** — add or remove line items freely
- **Amount in words** — auto-converts net pay to words
- **Custom fields** — add extra employee fields as needed
- **Fully responsive** — works on any modern browser, no installation required

## Usage

1. Open `index.html` in any modern browser
2. Fill in company name and address
3. Enter employee details (name, ID, pay period, pay date, etc.)
4. Add earnings and deductions
5. Select your currency
6. Click **Generate Payslip**
7. In the print dialog, set destination to **Save as PDF**

> **Tip:** Allow pop-ups for the page so the payslip preview can open.

## Deployment

This is a single static HTML file — deploy anywhere:

### GitHub Pages

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/puneet-mehta/free-payslip-generator.git
git push -u origin main
```

Then go to **Settings → Pages → Source → main branch** and your site will be live.

### Other Platforms

Works on Netlify, Vercel, Cloudflare Pages, or any static hosting — just upload `index.html`.

## Tech Stack

- Plain HTML, CSS, JavaScript — zero dependencies, zero build step
- [Inter](https://fonts.google.com/specimen/Inter) font via Google Fonts (PDF only)
- Browser native Print-to-PDF for payslip generation

## Privacy

No data ever leaves your device. There is no backend, no analytics, no cookies, and no third-party tracking.

## License

MIT
