# Small Business Financial Dashboard: Furniture Workshop

A real pro bono project for a two-person furniture workshop, built in two phases: first **what they sell, where, when and with what margin**, then **what they actually earn and where to focus**.

**Deliverables:** [Phase 1: Power BI dashboard (PDF)](Small%20Retailer%20Dashboard.pdf) · [Phase 1: Google Sheets version (PDF)](Small%20Retailer%20GS%20Analysis.pdf) · Phase 2: profit and capacity workbook, [open in browser](https://view.officeapps.live.com/op/view.aspx?src=https%3A%2F%2Fraw.githubusercontent.com%2FNassaux%2FSmall-Business-Financial-Dashboard%2Fmain%2FPhase%25202%2520-%2520Profit%2520and%2520Capacity.xlsx) or [download (.xlsx)](Phase%202%20-%20Profit%20and%20Capacity.xlsx)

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

**Note on margins:** phase 1 shows **gross margin** on VAT-inclusive prices: price minus materials and labour. It deliberately leaves out VAT, rent and other running costs to keep the first version simple. That's the first thing phase 2 corrects.

## Phase 2: what they really earn, and where to focus

Once the founders were comfortable with the basics, phase 2 answers the next questions in a single workbook that opens in Google Sheets: [`Phase 2 - Profit and Capacity.xlsx`](Phase%202%20-%20Profit%20and%20Capacity.xlsx). It uses the same sales log. Prices are entered as customers pay them, including 21% Belgian VAT, and every revenue figure is shown excluding VAT. Prices, costs, commissions, VAT and capacity sit on one Settings sheet, and every figure is a formula, so it updates as sales are added.

![Phase 2 summary](images/phase2-summary.png)

What it found:

1. **Check the data first.** 6 of the 20 sales don't match the agreed price list or store commission. Two lamps were entered at €2,500 instead of €500, and Store 2 appears at both 35% and 50%. At list prices and agreed commissions, net revenue excluding VAT is **€33.3K, not €37.1K (10% lower)**. The workbook now flags these rows automatically, so the founders can confirm or correct each one.
2. **The business covers its fixed costs easily.** Once VAT is taken out, the six months bring €37.1K of revenue and €22.1K of contribution after materials and labour. With illustrative fixed costs of €1,150 a month (rent, utilities, insurance, tools, marketing, accountant), **1.4 sales a month** break even. They average 4.3.
3. **The channel matters more than the product.** A table sold directly earns **€373 per hour of building**; the same table through Store 1 earns €141, and a lamp through Store 1 just €30. Partner stores bring visibility, but direct sales pay for the founders' time.
4. **Building time is the real constraint.** The founders also design, sell, network, handle logistics and do the finances, so assume 30% of their time goes to building: about 96 hours a month for two. Sales used 27% of that on average and 52% in the busiest month (March).
5. **A ceiling to plan around.** The what-if planner shows that with today's product and channel mix, building time caps operating profit at about **€12K a month**. Beyond that the options are higher prices, more tables sold direct (the best pay per hour), or help in the workshop.

**Inside the workbook.** The monthly P&L turns gross margin into operating profit and tracks building time:

![Monthly P&L sheet](images/phase2-monthly-pl.png)

The what-if planner works backwards from a profit goal: set the goal, a price change and the product and channel mix, and it returns the sales and building hours needed, with a verdict:

![What-if planner sheet](images/phase2-what-if-planner.png)

**[Open the workbook in your browser](https://view.officeapps.live.com/op/view.aspx?src=https%3A%2F%2Fraw.githubusercontent.com%2FNassaux%2FSmall-Business-Financial-Dashboard%2Fmain%2FPhase%25202%2520-%2520Profit%2520and%2520Capacity.xlsx)** (no download, all sheets). Or [download it](Phase%202%20-%20Profit%20and%20Capacity.xlsx) to try your own numbers: it opens in Excel or Google Sheets (File > Import).

**Workbook sheets:** Settings (prices, costs, commissions, fixed costs, founders' time) · Sales (the log, with automatic checks) · Monthly P&L · Per hour of work · Break-even · What-if planner (profit goal → sales and building hours needed) · Checks.

Fixed costs and the founders' time split are illustrative assumptions, clearly marked as such in the workbook, to be replaced with their real figures.

**Recommended setup for the founders:** for a two-person business, a Google Form to log each sale from a phone (dropdowns prevent typing errors), feeding the Google Sheet with the phase 2 logic, and a free Looker Studio dashboard shared with the two of them. Power BI was built for richer analysis, but sharing it securely needs paid licences.

## 💡 Next steps (when the founders need them)

- **Time tracking:** replace the assumed 30% building share with a few weeks of real hours, by activity.
- **Order IDs:** group several products shipped together under one order.
- **Client names (optional):** track repeat and custom buyers.
- **Receiving bank account:** see where each payment lands.

## 🧰 Tools

Google Sheets · Microsoft Excel · Power BI · Python (openpyxl, to build the phase 2 workbook)
