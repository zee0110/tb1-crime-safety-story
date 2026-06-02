# Crime Trends & Community Safety Story (Tableau)

An interactive Tableau dashboard and **story** tracking recorded crime across NSW
Local Government Areas — trends over time, seasonal patterns, geographic
hotspots, and the offence mix — designed to brief a non-technical community-safety
audience.

### ▶ Live interactive dashboard
**[View it on Tableau Public →](https://public.tableau.com/app/profile/mohammad.zeeshan5470/viz/TB1_Crime_Safety/CommunitySafetyStory?publish=yes)**

> **Tooling:** Tableau Public · symbol map (geographic hotspots) · story points ·
> dashboard actions · rate-per-100,000 normalisation for fair comparison.

---

## Dashboard preview

### Community Safety Story
![Story](images/01_story.png)

### Crime Map & Trends Dashboard
![Dashboard](images/02_dashboard.png)

---

## The problem

Raw incident counts mislead — a big city always has more incidents than a small
town. To compare communities fairly and brief decision-makers honestly, crime
must be viewed as a **rate per 100,000 people**, over time, and on a map. This
dashboard turns a monthly incident dataset into a clear community-safety
narrative.

**Key questions answered**
- Is recorded crime trending up or down across NSW?
- Which LGAs have the highest crime **rates** (not just raw counts)?
- Is there a seasonal pattern to offences?
- How does the offence mix differ between areas?

**Stakeholders:** community-safety teams, police-liaison and local-government
partners, policy teams, and executives.

---

## Approach

- **Rate normalisation** — `RatePer100k` makes large and small LGAs comparable.
- **Geographic hotspots** — a symbol map sized/coloured by crime rate.
- **Trend analysis** — incidents over 36 months, showing the downward trend and
  summer seasonality.
- **Offence mix** — breakdown by offence type, filterable.
- **Story** — story points walk an audience from "the overall trend" to "where
  the hotspots are" to "what's driving them."

---

## Key findings (illustrative data)

- Total recorded incidents trended **down** over 2022–2024 (~17,100 → ~15,800).
- A consistent **seasonal pattern** — incidents peak in summer months.
- On a per-capita basis, several **regional LGAs** (e.g. Coffs Harbour, Wagga
  Wagga, Dubbo) have higher rates than larger metropolitan areas — a pattern
  hidden by raw counts.

**Recommendation:** prioritise community-safety resources by **rate**, not raw
volume, focusing on the high-rate regional LGAs, and plan for seasonal peaks.

---

## How to open / reproduce

- **View live (no install):** Tableau Public link above.
- **Open the workbook:** download `TB1_Crime_Safety.twbx` and open in Tableau.
- **Data:** `data/crime_safety.csv` (one row per LGA × offence × month).

---

## About the data

Simulated, illustrative only. Structure mirrors **BOCSAR** (NSW Bureau of Crime
Statistics and Research) recorded-crime data — incidents by LGA, offence type and
month — joined to population for rate calculation. **Numbers are not official
statistics.**

Real source (for the live version):
- BOCSAR recorded crime data: <https://www.bocsar.nsw.gov.au>

---

## Repository structure

```
tb1-crime-safety-story/
├── README.md
├── TB1_Crime_Safety.twbx
├── data/
│   └── crime_safety.csv
└── images/
    ├── 01_story.png
    └── 02_dashboard.png
```

---

## Tools & techniques

Tableau Public · symbol maps · story points · dashboard actions · rate
normalisation (per 100k) · trend & seasonality analysis · geographic hotspot
analysis · data storytelling for non-technical audiences.
