# NutriNova Foods | Procurement and Financial Intelligence

**Academic team project · Power BI / DAX · 2026**

## Business challenge
Develop a procurement and risk-monitoring strategy for a **fictional food producer**, facing rising raw-material costs, supplier delivery risks and margin pressure. Findings below are **academic case results** and **scenario estimates**, not actual corporate outcomes.

## Case findings
- Sales increased by 5.1% to €15.05m (2026), while raw material costs increased by 11.6% to €2.61m.
- EBITDA margin decreased from 29.8% to 28.8%.
- 176 of 718 usable orders were late (24.5%); 3 of 10 materials had stock coverage shorter than the fastest delivery lead time.
- The hypothetical 35% cocoa price shock was modelled with contract and inventory assumptions. Estimated costs and mitigation effects are **simulations**, not implemented savings.

## Analytics methods
- Power BI semantic model with product, material, supplier, monthly sales, purchase and inventory tables.
- DAX KPIs for revenue, margin, procurement spend and late-delivery rates.
- Price/volume/mix decompositions, supplier scorecards, stock coverage alerts and concentration risk.
- Cocoa price-shock scenario analysis with fixed and mixed pricing, supplier pass-through sensitivity and inventory buffers.

See [selected_measures.dax](selected_measures.dax) for a selection of **original model formulas**. This selection is not a standalone executable report; measures depend on related tables and other measures from the PBIX.

## Collaboration and scope
Developed as a four-person academic project. My work included external data sourcing, cocoa shock sensitivity, comparing purchasing approaches and contributions to the financial/risk KPI framework. The dashboard and presentation were team deliverables; they are not represented as solo work.

## Technical cautions
- `As of date` is hardcoded to 2026-11-05, so contract alerts use a historical reference date.
- `Days of stock` sums inventory coverage days: totals across multiple materials may not be meaningful.
- `Offer saving on price alone` sums discount percentages and should not be read as a weighted portfolio saving.
- Cocoa estimates rely on monthly volume and contract pass-through assumptions. The scenario is not a realised cost reduction.
- Original DAX was exported from Power BI Desktop and has **not been independently validated against underlying tables**.

**Reproducibility:** Dataset and PBIX are not included. Running the DAX requires the original semantic model.

**Publication:** Team materials shared with permission, as confirmed by a team member.
