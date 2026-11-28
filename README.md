# KPI Dashboard

KPI Dashboard connects to a small business's accounting data and shows the finance team the numbers that matter most, in one place, without building spreadsheets by hand.

## Who it's for

Finance analysts and finance managers at small businesses.

## The problem

The numbers are already in the accounting system, but getting a clear picture takes work. Preparing a weekly view of what changed means checking several reports by hand, and important changes, like a jump in overdue invoices or a drop in cash, are easy to miss until they become a problem.

## What it does

- Connects to the business's accounting system (read-only).
- Calculates key KPIs such as revenue, expenses, gross margin, cash balance, accounts receivable, and accounts payable.
- Shows them on a single dashboard.

## First feature: weekly "Top 3 changes" panel

Each week, the dashboard shows the three KPIs that changed the most compared with the week before. For each one it shows:

- The KPI name and its current value
- How much it changed, in amount and percentage

## How we measure success

- North Star: weekly briefings shared from the dashboard
- Supporting metric: share of weekly active analysts who open the panel
- Guardrail 1: KPI values in the panel match their KPI tiles (no mismatches)
- Guardrail 2: share of shared briefings that the recipient opens

## Out of scope (for now)

- Writing or changing data in the accounting system
- AI-written text, such as explanations of why a KPI changed
- Budgeting, forecasting, or scenario planning
- Custom KPI builders or custom report designers
- Payroll, tax filing, or invoicing
- Large companies with multiple entities or currencies
- Support for more than one accounting system
- A mobile app
