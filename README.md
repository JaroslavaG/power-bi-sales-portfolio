# Power BI Sales Report — Portfolio Project

Interactive sales report built in Power BI Desktop on the Microsoft **AdventureWorksDW** sample dataset (reseller sales). Designed with a custom light-minimal 2026 look: white panel cards on a soft gray canvas, teal accent (`#14B8A6`), navy typography (`#16232E`).

*Slovenská verzia: [README.sk.md](README.sk.md)*

![Menu page](assets/screenshots/menu-en.png)

## Report pages

| Page | Content |
|------|---------|
| **Menu** | Landing page with navigation, project description and custom illustration |
| **Sales team** | Revenue vs. plan gauge, KPI cards, revenue by sales person (treemap), quarterly trends |
| **Products** | Category/subcategory matrix with conditional formatting, revenue by category (donut), revenue per country, TOP 20 resellers |

![Sales team page](assets/screenshots/sales-team-en.png)

![Products page](assets/screenshots/products-en.png)

## Files

- `reports/sales-report-EN.pbix` — English version
- `reports/sales-report-SK.pbix` — Slovak version
- `theme/teal-minimal-theme.json` — custom report theme (import via *View → Themes → Browse for themes*)
- `assets/backgrounds/` — page background images (generated programmatically with Python/Pillow at 2× scale)
- `data/` — source data files (AdventureWorksDW extracts)

## Highlights

- Custom page backgrounds with baked-in headers and panel cards for a consistent grid layout
- Custom theme: transparent visual backgrounds, navy table headers, consistent Segoe UI typography
- DAX measures for plan vs. actual comparison (YoY, cumulative, % fulfilment)
- Bilingual delivery (SK / EN)

## Data source

[AdventureWorksDW sample database](https://learn.microsoft.com/en-us/sql/samples/adventureworks-install-configure) © Microsoft — used for educational/portfolio purposes.

---
*Jaroslava Guspanová · Power BI portfolio*
