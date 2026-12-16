# Small Business Financial Dashboard: Furniture Workshop

A real pro bono project for a two-person furniture workshop, built in two phases: first **what they sell, where, when and with what margin**, then **what they actually earn and where to focus**.

**Deliverables:** [Phase 1: Power BI dashboard (PDF)](Small%20Retailer%20Dashboard.pdf) · [Phase 1: Google Sheets version (PDF)](Small%20Retailer%20GS%20Analysis.pdf) · [Phase 2: profit and capacity workbook (.xlsx)](Phase%202%20-%20Profit%20and%20Capacity.xlsx)

> **Confidentiality:** all data shown here (products, channels and amounts) is fictitious and has been modified to protect the client.

![Phase 1: Power BI overview](images/phase1-powerbi-overview.png)

## 📌 The client

Two founders design and make handcrafted lamps, sofas and tables, with no employees. They sell through their own store, one-off orders, and two partner stores that take a commission. Demand was growing, but they had no clear view of their revenue, production costs or profit.

The brief was a tool the founders could use themselves, without any finance background: **what did we sell, where, when, for how much, and are we making money?**

## Phase 1: see the business (2025)

**Start from the unit economics.** Each product's cost is built from its materials and the hours it takes, so the founders can see where the money goes:

![Unit cost per product](images/phase1-unit-costs.png)

**Then track every sale:** revenue, production cost, profit and margin by product, by channel and by month, with filters for each.

**Two tools for two needs:**
- **Google Sheets** is the founders' everyday tool: free, shared, and easy to update after each sale. Charts and pivot tables give the overview.
- **Power BI** (connected to Excel) is the richer version, with filters for deeper questions.

**Note on margins:** phase 1 shows **gross margin**: price minus materials and labour. It deliberately leaves out rent and other running costs to keep the first version simple. That's the first thing phase 2 adds.

## Phase 2: what they really earn, and where to focus

Once the founders were comfortable with the basics, phase 2 answers the next questions in a single workbook that opens in Google Sheets: [`Phase 2 - Profit and Capacity.xlsx`](Phase%202%20-%20Profit%20and%20Capacity.xlsx). It uses the same sales log. Prices, costs, commissions and capacity sit on one Settings sheet, and every figure is a formula, so it updates as sales are added.

![Phase 2 summary](images/phase2-summary.png)

What it found:

1. **Check the data first.** 6 of the 20 sales don't match the agreed price list or store commission. Two lamps were entered at €2,500 instead of €500, and Store 2 appears at both 35% and 50%. At list prices and agreed commissions, net revenue is **€40.3K, not €44.9K (10% lower)**. The workbook now flags these rows automatically, so the founders can confirm or correct each one.
2. **The business covers its costs easily.** With illustrative fixed costs of €1,150 a month (rent, utilities, insurance, tools, marketing, accountant), about **one sale a month** breaks even. They average 4.3.
3. **The channel matters more than the product.** A table sold directly earns **€470 per hour of work**; the same table through Store 1 earns €190, and a lamp through Store 1 just €44. Partner stores bring visibility, but direct sales pay for the founders' time.
4. **The workshop is mostly idle.** Sales used about 26 hours of work a month, **13% of an assumed 200-hour capacity**. Growth depends on selling more, not producing more: the spare hours alone could make around 35 more tables a month.

**Workbook sheets:** Settings (prices, costs, commissions, fixed costs, capacity) · Sales (the log, with automatic checks) · Monthly P&L · Per hour of work · Break-even · Checks.

Fixed costs and capacity are illustrative assumptions, clearly marked as such in the workbook, to be replaced with the founders' real figures.

## 💡 Next steps

- **Order IDs:** group several products shipped together under one order.
- **Client names (optional):** track repeat and custom buyers.
- **Receiving bank account:** see where each payment lands.
- **Pricing what-ifs:** test a price change or a new store commission before agreeing to it.

## 🧰 Tools

Google Sheets · Microsoft Excel · Power BI · Python (openpyxl, to build the phase 2 workbook)
