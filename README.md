# Risk Desk: Position Size Calculator

A free position size and risk-reward calculator for leveraged trading: **crypto perpetual futures, CFDs and forex**.
Enter your capital, entry, technical stop loss and leverage, and it tells you how big your trade should be so that hitting your stop loses only the risk you chose, costs included.

**Live app:** https://greatcyan.github.io/RiskCalculator/

---

## Features

- **Position sizing from your stop loss.** Risk a fixed % of capital on every trade.
- **Two modes**
  - **Crypto:** perpetual futures with a % trading fee and an estimated liquidation price.
  - **CFD / FX:** lots, contract size, pip value, spread, commission and broker stop-out level.
- **Long and short** trades, with a check that the stop loss is on the correct side of entry.
- **Margin required** shown up front: the money you actually put up to open the trade.
- **Reward : risk and profit at take profit**, net of fees and spread.
- **Warnings** when:
  - liquidation would hit before your stop
  - your margin level at the stop is near the broker's stop-out
  - your capital is too small for the size
  - the minimum lot risks more than you planned
  - your reward : risk is below 1 : 1.5
  - you risk more than 3% per trade
- **Price ladder** showing stop loss, entry, take profit and liquidation on one line.
- **Pre-trade psychology checklist** that shows the exact amount you could lose.
- **Copy trade summary** for your trading journal.
- **Risk management quotes** that rotate automatically.
- **Works on desktop and mobile.** The whole calculator fits on one screen on wide displays.

## Privacy

This calculator **never saves or sends your data**. Everything is calculated in your browser and cleared when you close or refresh the page. There is no server, no tracking and no analytics.

---

## How to use

### Crypto perpetuals

1. Choose **Crypto** and **Long** or **Short**.
2. Enter your **capital** (USDT) and your **risk per trade** (1% is a common choice).
3. Enter your **entry price** and **technical stop loss**:
   - Long: stop below entry.
   - Short: stop above entry.
4. Set your **leverage** and, optionally, a **take profit**.
5. Adjust the **fee per side** if your exchange charges something other than about 0.05%.
6. Read the result:
   - **Margin required:** what the exchange takes from your balance to open the trade.
   - **Position size:** the total trade value to enter on the exchange.
   - **Risk if stopped:** what you lose if the stop is hit.

### CFD / Forex

1. Choose **CFD / FX** and **Long** or **Short**.
2. Pick an **instrument type** (Forex, JPY pair, Gold, Index, Oil, Stock). This fills in a typical contract size, pip size and spread.
3. Set your **account currency** (e.g. USD) and how the price currency relates to it:
   - EUR/USD on a USD account: **price is in my account currency**.
   - USD/JPY on a USD account: **my account currency is the base**.
   - Other pairs: enter a conversion rate.
4. Enter capital, risk %, entry, stop loss, leverage (e.g. 1:30) and an optional take profit.
5. Check the **contract size, pip size, commission, lot step and stop-out level** against your broker's contract specifications.
6. Read the result: **lots to trade**, margin required, pip value, risk if stopped and margin level at your stop.

> **Tip:** Lots are always rounded **down** to your broker's lot step, so your real risk is never more than you chose.

---

## How it calculates

**Crypto mode**

```
Risk amount     = capital × risk %
Loss per unit   = |entry − stop| + fee × (entry + stop)
Quantity        = risk amount ÷ loss per unit
Position size   = quantity × entry
Margin required = position size ÷ leverage
Est. liquidation (isolated, ~0.5% maintenance margin):
  Long  = entry × (1 − 1/leverage + 0.005)
  Short = entry × (1 + 1/leverage − 0.005)
```

**CFD / FX mode**

```
Loss per unit   = (|entry − stop| + spread × pip size) × conversion rate + commission ÷ contract size
Lots            = risk amount ÷ loss per unit ÷ contract size   (rounded down to lot step)
Pip value / lot = contract size × pip size × conversion rate
Margin required = lots × contract size × entry × conversion rate ÷ leverage
Margin level at stop = (capital − risk) ÷ margin × 100%
```

**Leverage does not change your risk.** It only changes how much margin the trade locks up and how close liquidation or stop-out is.

---

## Limitations

- The liquidation price is an **estimate**. Always check the exact figure on your exchange before placing the order.
- **Funding (perps) and swap (CFDs)** for holding overnight are not included.
- Margin level assumes this is your **only open position**.
- Contract sizes and pip sizes **vary by broker**. Use your broker's specs.
- Slippage and gaps are not modelled.

---

## Run it yourself

It is a single self-contained `index.html` file with no build step and no dependencies.

- **Locally:** download `index.html` and open it in any browser.
- **GitHub Pages:**
  1. Fork or create a repository and upload `index.html` to the root.
  2. Go to **Settings → Pages**.
  3. Set **Source** to *Deploy from a branch*, choose **main** and **/ (root)**, then click **Save**.
  4. After 1–2 minutes your site is live at `https://<your-username>.github.io/<repo-name>/`.

---

## Disclaimer

This tool is for **planning and educational purposes only** and is **not financial advice**. Trading leveraged products such as perpetual futures, CFDs and forex carries a high risk of losing money. Always do your own research and only trade with money you can afford to lose.

---

## Connect

Built by **Cyrus Baruc**

- LinkedIn: https://www.linkedin.com/in/cyrus-baruc/
- Facebook: https://www.facebook.com/cyrusbaruc
