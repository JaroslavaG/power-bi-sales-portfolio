# Power BI report predaja — portfólio projekt

Interaktívny report predaja vytvorený v Power BI Desktop nad vzorovou databázou Microsoft **AdventureWorksDW** (reseller sales). Vlastný svetlý minimalistický dizajn 2026: biele panelové karty na svetlosivom plátne, teal akcent (`#14B8A6`), navy typografia (`#16232E`).

*English version: [README.md](README.md)*

![Stránka Menu](assets/screenshots/menu-sk.png)

## Stránky reportu

| Stránka | Obsah |
|---------|-------|
| **Menu** | Úvodná stránka s navigáciou, popisom projektu a vlastnou ilustráciou |
| **Obchodníci** | Plnenie plánu (gauge), KPI karty, predaj podľa obchodníka (treemap), kvartálne trendy |
| **Produkty** | Matica kategórií s podmieneným formátovaním, predaj podľa kategórie (donut), predaj po krajinách, TOP 20 predajcov |

![Stránka Obchodníci](assets/screenshots/obchodnici-sk.png)

![Stránka Produkty](assets/screenshots/produkty-sk.png)

## Súbory

- `reports/sales-report-SK.pbix` — slovenská verzia
- `reports/sales-report-EN.pbix` — anglická verzia
- `theme/teal-minimal-theme.json` — vlastná téma reportu (import cez *View → Themes → Browse for themes*)
- `assets/backgrounds/` — obrázky pozadí stránok (generované programovo v Pythone/Pillow v 2× mierke)
- `data/` — zdrojové dáta (extrakty z AdventureWorksDW)

## Zaujímavosti

- Vlastné pozadia stránok so zapečeným headerom a panelovými kartami pre konzistentnú mriežku
- Vlastná téma: priehľadné pozadia vizuálov, navy hlavičky tabuliek, jednotná typografia Segoe UI
- DAX measures pre porovnanie plánu a skutočnosti (YoY, kumulatívne, % plnenia)
- Dvojjazyčné spracovanie (SK / EN)

## Zdroj dát

[Vzorová databáza AdventureWorksDW](https://learn.microsoft.com/en-us/sql/samples/adventureworks-install-configure) © Microsoft — použité na vzdelávacie/portfóliové účely.

---
*Jaroslava Guspanová · Power BI portfólio*
