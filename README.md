# 💰 Expense Tracker

A clean, dependency-free web app to track income and expenses, with category-wise spending charts. Data is saved in the browser with localStorage — no sign-up, no server, no data leaving your device.

## 🔗 Live

**https://jay200626.github.io/expense-tracker** — open it, add a few transactions, and they'll still be there when you come back.

## ✨ Features

- Add income & expenses with category, amount and date
- Live totals: balance, income, expenses
- Category-wise spending bar chart
- Delete transactions
- Data persists in the browser (localStorage)
- Input validation + empty states
- Responsive layout, Indian Rupee formatting (₹)

## 🛠️ Built with

`JavaScript` (vanilla, no libraries) · `HTML5` · `CSS3` · `localStorage` — deployed on **GitHub Pages**

## 🚀 Run it locally

Open `index.html` in any browser. Done.

## 📌 What I learned

- How to structure a small app as **state → save → render**, so the UI never drifts out of sync
- That `localStorage` stores strings, not objects — so everything goes through `JSON.stringify` / `JSON.parse`
- How to build DOM elements safely with `createElement` and `textContent` instead of `innerHTML`
- Array methods in practice: `filter`, `reduce`, `forEach`, `map`
