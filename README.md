# 📐 Position Size & Risk Calculator

A web tool for traders. Enter your account balance, risk % and stop-loss, and it calculates the **lot size** so every trade risks the same fixed amount of money.

**Live demo:** https://mn-guail.github.io/position-size-calculator/

## Features
- Markets: gold (XAU/USD), Nasdaq (NAS100), Dow Jones (US30), U.S. oil (WTI) and EUR/USD
- Two input modes: entry + stop price, or stop distance
- Shows max risk, actual risk after rounding, trade direction (long/short)
- Optional take-profit: potential profit and reward-to-risk ratio
- Risk meter (conservative / moderate / aggressive) and input warnings
- Responsive design, works on phones
- Plain HTML, CSS and JavaScript in one file, with no libraries

## How it works
```
risk $ = balance × risk %
lots   = risk $ ÷ (stop distance × $ per 1.0 move per lot)
```
Lots are rounded **down** to 0.01, so the trade never risks more than planned.

Example: $10,000 account, 1% risk, gold stop $5 away → $100 ÷ (5 × $100) = **0.20 lots**.

## Run it
Open `index.html` in any browser, or use the live demo link above.

## Note
Contract values are common CFD defaults and differ between brokers, so you can edit the "$ per 1.0 move, per lot" field to match yours. This is a learning tool, not financial advice.

---
Made by Mohammed Guail
