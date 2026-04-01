# IE376 Master Production Scheduling – TerraTaste Delights

## Overview
This project was developed for IE376 – Production Information Systems and focuses on building a master production schedule for TerraTaste Delights, a producer of healthy snack products.

The case involves planning production and raw material replenishment decisions over a 13-week horizon for two products:
- Granola bars
- Oat cookies

The goal is to balance production, inventory, overtime, and backorder decisions under capacity and supply constraints.

---

## Objective
Develop a master production schedule (MPS) and raw material ordering plan that minimizes total expected cost, including:
- Inventory holding costs
- Backorder costs
- Overtime costs
- End-of-horizon leftover inventory penalties

---

## Problem Description
The production system includes:
- Two finished products with seasonal demand
- Limited weekly production capacity
- Overtime option with additional cost
- A critical raw material (dates) with a two-week lead time from the main supplier
- Immediate but more expensive emergency sourcing from a local supplier
- Frozen-zone planning constraints for production stability

The planning horizon covers weeks 1–13, with week 1 production already fixed by prior decisions.

---

## Key Decisions
- Weekly production quantities for granola bars
- Weekly production quantities for oat cookies
- Weekly order quantities for dates from the regular supplier
- Revisions to the production plan as actual demand is revealed over time

---

## Main Concepts Used
- Master Production Scheduling (MPS)
- Demand forecasting
- Inventory management
- Backorder management
- Capacity planning
- Overtime planning
- Material replenishment with lead times
- Rolling-horizon decision making

---

## Technologies Used
- Microsoft Excel
- Forecasting and planning spreadsheets
- Quantitative production planning methods

---

## Project Structure
ie376-master-production-scheduling/
├── README.md
├── report/
│   └── TerraTaste_Delights_Report.pdf
├── data/
│   └── actual-final-forecasted-demand.xlsx
└── docs/
    └── TerraTaste_Delights_Case.pdf

---

## Files
- `TerraTaste_Delights_Case.pdf` : case description and project requirements
- `actual-final-forecasted-demand.xlsx` : demand forecast and planning data
- `TerraTaste_Delights_Report.pdf` : final report and methodology

---

## Industrial Engineering Perspective
This project reflects core industrial engineering topics such as:
- Aggregate and detailed production planning
- Trade-offs between inventory, shortage, and overtime costs
- Supply lead-time management
- Decision-making under uncertainty
- Rolling planning in constrained production systems

---

## Notes
This project was developed as a case-based production planning study. It combines forecasting with operational decision-making in a multi-period planning environment.
