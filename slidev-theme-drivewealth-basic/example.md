---
theme: ./
layout: cover
---

# Embed Investing in Your Business

Powering investing experiences for global leaders and disruptors

---
layout: default
---

# What is DriveWealth?

DriveWealth's technology platform powers investing experiences for global leaders and disruptors.

- 📈 **API-First** — fractional share trading via a modern REST API
- 🌍 **Global Reach** — serve clients in 150+ countries
- 🏦 **Institutional Grade** — regulatory compliance built in
- ⚡ **Real-Time** — live market data and order execution
- 🔒 **Secure** — SOC 2 certified infrastructure

---
layout: section
---

# Our Platform

---
layout: two-cols
---

# Core Capabilities

::left::

### Trading
- Fractional shares
- Market & limit orders
- Real-time execution
- Portfolio rebalancing

### Data
- Live market feeds
- Historical pricing
- Corporate actions

::right::

### Accounts
- Instant account opening
- KYC/AML built-in
- Multi-currency support
- Tax reporting

### Compliance
- FINRA/SEC regulated
- Automated reporting
- Audit trail

---
layout: intro
---

# Democratizing Access to Financial Independence

Every investor deserves the power of portfolio diversification.

---
layout: default
---

# Color Palette

<div style="display:flex;gap:12px;flex-wrap:wrap;margin-top:16px;">
  <div style="background:#FFCC40;width:80px;height:80px;border-radius:8px;display:flex;align-items:flex-end;padding:6px;font-size:10px;font-weight:700;">Yellow</div>
  <div style="background:#000000;width:80px;height:80px;border-radius:8px;display:flex;align-items:flex-end;padding:6px;font-size:10px;font-weight:700;color:#fff;">Black</div>
  <div style="background:#2452F2;width:80px;height:80px;border-radius:8px;display:flex;align-items:flex-end;padding:6px;font-size:10px;font-weight:700;color:#fff;">Blue</div>
  <div style="background:#7AC843;width:80px;height:80px;border-radius:8px;display:flex;align-items:flex-end;padding:6px;font-size:10px;font-weight:700;">Green</div>
  <div style="background:#FF921E;width:80px;height:80px;border-radius:8px;display:flex;align-items:flex-end;padding:6px;font-size:10px;font-weight:700;">Orange</div>
  <div style="background:#91A8F8;width:80px;height:80px;border-radius:8px;display:flex;align-items:flex-end;padding:6px;font-size:10px;font-weight:700;">Purple</div>
  <div style="background:#F5F6F8;width:80px;height:80px;border-radius:8px;border:1px solid #eee;display:flex;align-items:flex-end;padding:6px;font-size:10px;font-weight:700;">Gray</div>
</div>

---
layout: default
---

# Code Example

```ts {all}
import DriveWealth from '@drivewealth/api'

const dw = new DriveWealth({ apiKey: process.env.DW_API_KEY })

// Open a brokerage account
const account = await dw.accounts.create({
  userId: 'user_123',
  type: 'LIVE',
  currency: 'USD',
})

// Place a fractional share order
const order = await dw.orders.create({
  accountId: account.id,
  symbol: 'AAPL',
  side: 'BUY',
  amount: 10.00, // $10 of AAPL
})
```

---
layout: cover
---

# Let's Build Together

[drivewealth.com](https://drivewealth.com)
