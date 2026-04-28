# WarmeHands Inventory Dashboard | Claude Code + Power BI MCP

> Inventory analysis dashboard built in **Power BI** using a **fictional DataCamp dataset**, with **Claude Code + Power BI MCP** used for data modeling, DAX, and report buildout.

![Dashboard Showcase](screenshots/dashboard_showcase.png)

## How To View

There are 3 practical ways people can view this project:

1. **On GitHub**
The README screenshots show the dashboard immediately.

2. **In a browser**
The repo includes `WarmeHands_Dashboard.html` as a standalone public preview.
If GitHub Pages is enabled for the repo, the HTML preview can be opened directly in the browser.

3. **In Power BI Desktop**
The Power BI project files are included through the `.pbip` structure for anyone who wants to inspect the model/report setup locally.

## Overview

This project started as a Power BI inventory and sales analysis build using WarmeHands Inc. sample data from DataCamp.  
The main point of the repo is to show that I can work with modern AI-assisted analytics workflows, specifically:

- `Claude Code`
- `Power BI MCP`
- `Power Query`
- `DAX`
- `.pbip` project structure

Because GitHub does not natively preview a Power BI dashboard, this repo also includes a **standalone HTML version** of the dashboard so the work can be viewed publicly.

## Project Goal

The goal was not to build a production BI solution for a real company.  
The goal was to build a solid portfolio project that demonstrates:

- practical Power BI dashboard development
- inventory analysis and business reporting logic
- AI-assisted workflow using Claude Code and Power BI MCP
- a shareable public demo format for GitHub

## Dataset

- Source: **DataCamp**
- Type: **fictional / educational retail inventory data**
- Theme: inventory, sales, profitability, stock health, and reorder support

Note:

- the public repo is focused on the finished project and preview assets
- raw course-source files are not included in the public upload

## What Was Built

### Power BI project

The core project was built in Power BI and includes:

- data cleaning in Power Query
- a star-schema style model around `Orders`
- DAX measures for revenue, units sold, gross profit, gross margin, remaining stock, days of supply, and inventory turnover
- report pages for executive summary, inventory status, product profitability, purchase decisions, SKU detail, and country detail

### Public dashboard preview

To make the dashboard easy to view on GitHub, I included:

- `WarmeHands_Dashboard.html` as a standalone dashboard preview
- screenshots of the main report pages
- an example of HTML rendered from DAX using the Power BI HTML Content visual

Note:

- the HTML preview is the easiest public-facing version of the project
- some web preview elements are simplified for sharing outside Power BI
- if the data changes, the standalone HTML file needs to be regenerated

## How Claude Code + Power BI MCP Was Used

This project was built with me directing the work and validating the output, while using Claude Code + Power BI MCP as a technical collaborator.

Claude was used to help with:

- Power Query cleaning logic
- schema and relationship setup
- DAX measures
- ABC classification logic
- dashboard page structure
- HTML dashboard generation for public sharing

The value here is not “AI built everything automatically.”  
The value is that I am actively using modern AI tooling in a practical Power BI workflow.

## Why The Dashboard Is Shared As HTML

The dashboard itself was built in Power BI, but GitHub is not a natural place to publish interactive `.pbip` or `.pbix` reports.

So for public viewing:

- the **source project** is Power BI
- the **public demo layer** is HTML
- the **repo story** is still Power BI + Claude Code + MCP

This made it possible to publish a dashboard preview that anyone can open in a browser while still keeping the Power BI project files in the repo.

## Screenshots

### Executive Summary
![Executive Summary](screenshots/exec_summary_clean.png)

### Inventory Status
![Inventory Status](screenshots/inventory_status.png)

### Purchase Decision Support
![Purchase Decisions](screenshots/purchase_decisions.png)

### HTML Content Visual via DAX
![HTML DAX Visual](screenshots/html_dax_visual.png)

## Key Analysis Areas

- **Sales performance:** revenue, units sold, order count, customer count
- **Inventory health:** days of supply, remaining stock, turnover, at-risk SKUs
- **Product profitability:** gross profit, gross margin, SKU/category comparison
- **ABC analysis:** high-value vs lower-priority products
- **Purchase support:** reorder-focused views using lead-time logic in the public HTML preview

## Repo Structure

```text
Customer_Inventory_analysis/
├── index.html
├── report.pbip
├── report.Report/
├── report.SemanticModel/
├── screenshots/
│   ├── dashboard_showcase.png
│   ├── exec_summary_clean.png
│   ├── inventory_status.png
│   ├── purchase_decisions.png
│   └── html_dax_visual.png
├── WarmeHands_Dashboard.html
├── All_HTML_Measures.dax
└── .gitignore
```

## Tools & Stack

| Tool | Purpose |
|---|---|
| **Power BI Desktop** | Data model and report development |
| **Power Query** | Data cleaning and shaping |
| **DAX** | Measures and analytical logic |
| **Claude Code** | AI-assisted development workflow |
| **Power BI MCP** | Model-aware interaction with the Power BI project |
| **Chart.js** | Charts in the standalone HTML preview |

## Credits

Dataset provided by **[DataCamp](https://www.datacamp.com)**.  
All business data used here is fictional and included for educational / portfolio purposes.

## License

This project is for educational and portfolio use.
