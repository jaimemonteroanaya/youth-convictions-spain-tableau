# Youth Convictions in Spain by Region: Tableau Dashboard

Interactive Tableau dashboard showing how many minors (aged 14 to 17) were convicted in each Spanish autonomous community from 2007 to 2025. I built it for the website of **PAIP - Observatorio de Justicia Juvenil** (a juvenile justice observatory), using official data from Spain's National Statistics Institute (INE).

**[▶ Open the interactive dashboard on Tableau Public](https://public.tableau.com/views/MenorescondenadosporcomunidadautnomaenEspaa2007-2025/MenorescondenadosporcomunidadautnomaenEspaa2007-2025)**

[![Dashboard preview](https://public.tableau.com/static/images/Me/MenorescondenadosporcomunidadautnomaenEspaa2007-2025/MenorescondenadosporcomunidadautnomaenEspaa2007-2025/1.png)](https://public.tableau.com/views/MenorescondenadosporcomunidadautnomaenEspaa2007-2025/MenorescondenadosporcomunidadautnomaenEspaa2007-2025)

## What the dashboard shows

- **Map by region:** conviction rate per 100,000 minors in each autonomous community. A slider moves through the years 2007–2025.
- **National trend:** the rate for Spain as a whole across all 19 years.
- **Tooltips:** hovering over a region shows its convictions, its population aged 14 to 17 and its rate for the selected year.

## Why a rate instead of raw numbers

Raw counts mostly reflect population size: Andalusia will always have more convictions than La Rioja. Dividing by the population aged 14 to 17, the age range of criminal responsibility for minors in Spain (Organic Law 5/2000), makes regions and years comparable:

`rate = minors convicted / population aged 14-17 × 100,000`

My national figure for 2025 (619 per 100,000) matches the rate published by INE (6.2 per 1,000), which validates the calculation.

## Key findings

- **The national rate fell by 41% from its 2010 peak**, from 1,042 to 619 per 100,000 in 2025. Raw convictions fell by only 27%, because the population aged 14 to 17 grew over the period.
- **The lowest rates in 2025** were in Madrid (411), Castilla-La Mancha (481) and Cantabria (515). **The highest on the mainland** were in Castilla y León (946), La Rioja (928) and Asturias (918).
- **Ceuta (4,997) and Melilla (2,230) are outliers.** Their small populations of minors push their rates far above the rest, so the colour scale is capped at 1,800 to keep the other regions distinguishable.
- **2020 shows a sharp drop** (582), which coincides with the COVID-19 pandemic and the slowdown of court activity.

## How it was built

1. Cleaned the original spreadsheet and reshaped it into long format (one row per region and year) for Tableau.
2. Added the population aged 14 to 17 from the INE API and calculated the rate.
3. Built the dashboard in Tableau: a filled map with a fixed colour scale, a year slider shared by the map, and a line chart of the national trend.
4. Published it on Tableau Public so it can be embedded in the PAIP - Observatorio de Justicia Juvenil website.

**Tools:** Tableau, Excel, INE open data.

## Project structure

```
├── data/
│   ├── menores_condenados_ccaa_2007_2025.csv     data by region and year
│   └── menores_condenados_espana_2007_2025.csv   national totals
└── src/
    └── youth_convictions_spain.twbx              Tableau workbook
```

## Run it

Open the [dashboard on Tableau Public](https://public.tableau.com/views/MenorescondenadosporcomunidadautnomaenEspaa2007-2025/MenorescondenadosporcomunidadautnomaenEspaa2007-2025), or download `src/youth_convictions_spain.twbx` and open it with the free Tableau Desktop Public Edition.

## Data

| File | Content |
|------|---------|
| `data/menores_condenados_ccaa_2007_2025.csv` | One row per region and year (19 regions × 19 years = 361 rows): convictions, population aged 14-17 and rate |
| `data/menores_condenados_espana_2007_2025.csv` | National totals by year |

Column names are in Spanish, as in the dashboard: `Comunidad autónoma` (region), `Código INE` (INE region code), `Año` (year), `Menores condenados` (minors convicted), `Población de 14 a 17 años` (population aged 14-17) and `Condenados por 100.000 menores` (rate).

The 19 regions add up exactly to the national total in every year.

**Sources**
- Convictions: INE, *Estadística de la Población Condenada Menor de Edad* (formerly *Estadística de Condenados: Menores*), minors aged 14 to 17 with a final conviction.
- Population: INE, *Estadística Continua de Población*, table 56940, population aged 14, 15, 16 and 17 on 1 January of each year.

---

Built by **Jaime Montero Anaya** for the website of PAIP - Observatorio de Justicia Juvenil. Dashboard labels are in Spanish.

[LinkedIn](https://www.linkedin.com/in/jaime-montero-anaya-5b64b12a3) · [More projects](https://github.com/jaimemonteroanaya)
