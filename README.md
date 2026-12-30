# 📈 Invest Calc

A simple investment portfolio calculator that compares personal portfolio performance with the S&P 500 using the SXR8 ETF.

## 🚀 About the project

Invest Calc allows users to:

- add portfolio transactions, including deposits, withdrawals, and portfolio values
- calculate portfolio returns using XIRR
- compare results with the SXR8 ETF
- see how the portfolio performed compared with investing the same cash flows in SXR8

## ✨ Features

✅ Portfolio transaction tracking
✅ XIRR return calculation
✅ SXR8 benchmark comparison
✅ Automatic profit and return calculation
✅ Local browser storage
✅ Optional Google sign-in and Firebase cloud storage

## 🧮 Why SXR8 comparison?

The portfolio is compared with SXR8 instead of a USD-based S&P 500 ETF because SXR8 is traded in euros.

This removes the effect of EUR/USD exchange rate changes and provides a more accurate comparison for an investor whose portfolio is also measured in euros.

## 🌐 Market data

The app requests historical SXR8 data through a Cloudflare Worker. The Worker fetches the data from Yahoo Finance and returns it to the app, avoiding a direct browser request to Yahoo Finance that would be blocked by CORS.

The Worker is deployed separately from the React app on Cloudflare Workers.

## 💾 Data storage

- Portfolio transactions are saved in the browser's `localStorage`.
- If the user signs in with Google, the app also saves and loads portfolio transactions from Firebase Firestore.
- SXR8 market data is fetched through the Cloudflare Worker.

## 🛠️ Technologies

- React
- Vite
- JavaScript
- Firebase Authentication
- Firebase Firestore
- Cloudflare Workers
- Yahoo Finance chart data

## 📦 Installation

Clone the repository:

```bash
git clone https://github.com/sirlikont/portfellikalkulaator.git
cd portfellikalkulaator
```

Install dependencies:
```bash
npm install
```

Run development server:
```bash
npm run dev
```

Build production version:
```bash
npm run build
```
🌐 Live demo

[https://sirlikont.github.io/portfellikalkulaator/](https://sirlikont.github.io/portfellikalkulaator/)



📄 License

This project is for educational purposes.

Author: Sirli Kont
Contact: sirli.kont@gmail.com