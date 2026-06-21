# GHG Emissions Calculation

A structured greenhouse gas (GHG) inventory exercise covering Scope 1, 2, and partial Scope 3 emissions for a multi-location manufacturing company — built using real-world emission factors, data quality flagging, and GHG Protocol-aligned methodology.

---

## Project Overview

This project simulates a real-world GHG accounting engagement. Given messy, incomplete operational data across business travel, utilities, and procurement, the task was to:

- Classify emissions across Scope 1, 2, and Scope 3 categories
- Source and apply appropriate emission factors for each activity
- Handle missing and inconsistent data with documented assumptions
- Produce a structured emissions summary with confidence ratings
- Identify data gaps for future inventory improvement

**Total Emissions Calculated: ~22,387 tCO₂e** (Scope 1 + 2 + partial Scope 3)

![alt text](images/image-1.png)

---

## Files

| File | Description |
|------|-------------|
| `GHG_Calculation_Aditya_Kumar.xlsx` | Main workbook — emission factors, calculations, and summary across 4 sheets |
| `Methodology_Notes_Aditya_Kumar.docx` | Detailed methodology: scope classification, EF sources, assumptions, and data gaps |

---

## What the Workbook Covers

### Scope 1 — Direct Emissions
Combustion of natural gas and diesel across Delhi HQ and Mumbai Office, calculated from monthly consumption records over 12 months (Delhi) and 6 months (Mumbai).

### Scope 2 — Electricity
Purchased electricity calculated using the **CEA India grid emission factor (0.71 kg CO₂e/kWh)** — the country-specific factor from the Central Electricity Authority of India, rather than a global average.

### Scope 3 (Partial)
- **Category 6 – Business Travel:** 19 employee trips across flights, trains, and car/cab across domestic and international routes
- **Category 1 – Purchased Goods:** Steel, chemicals, packaging, and plastics calculated using activity-based method (quantity × emission factor)

---

## Emission Factor Sources

| Activity | Source |
|----------|--------|
| Flights, hotel, car, logistics, materials | UK DEFRA 2025 |
| Electricity (India grid) | CEA India CO₂ Baseline V21 |
| Train travel (India) | India GHG Program |
| Steel | World Steel Association |

**Why DEFRA 2025?** DEFRA (UK Department for Energy and Net Zero) publishes one of the most comprehensive and regularly updated publicly available EF datasets, widely used in GHG accounting where country-specific factors are unavailable.

![Emisssion Factors](images/image.png)

---

## How Missing Data Was Handled

Real operational data is rarely clean. Key decisions made:

- **Missing utility readings** — estimated using simple linear interpolation from adjacent available months (flagged per entry)
- **Missing trip distances** — estimated using Google Maps routing (e.g. Mumbai–Delhi by train: 1,384 km; Delhi–London by flight: 6,731 km)
- **Cancelled trips** — excluded from calculations (flagged in data)
- **Service categories** (IT equipment, consulting, waste) — excluded from Scope 3 Cat 1 due to insufficient quantity data for activity-based calculation; noted as data gaps

Each entry in the workbook is flagged with a **confidence level** (High / Medium) and coverage note, following standard GHG inventory quality practice.

---

## Emissions Summary

| Scope | Category | tCO₂e |
|-------|----------|--------|
| Scope 1 | Natural Gas + Diesel | 358.9 |
| Scope 2 | Electricity | 523.5 |
| Scope 3 (Partial) | Business Travel + Purchased Goods | 21,504.4 |
| **Total** | | **~22,387** |

> Scope 3 is dominated by upstream purchased goods (steel and chemicals), which is typical for manufacturing-type operations.

---

## Known Data Gaps

The following Scope 3 categories were identified but could not be calculated due to insufficient data:

- Cat 1: IT equipment, office supplies (no quantity data)
- Cat 4: Logistics (shipment count available, but tonne-km data missing)
- Cat 5: Waste disposal (weight data unavailable)

These gaps are documented and would be the priority for data collection in a next inventory cycle.

---

## Tools & Methodology

- **Tool:** Microsoft Excel
- **Framework:** GHG Protocol Corporate Standard (Scope 1, 2, 3)
- **Method:** Activity-based calculation (activity data × emission factor)
- **EF Version:** DEFRA 2025, CEA V21, India GHG Program

---

**Author:** Aditya Kumar
[LinkedIn ↗](https://www.linkedin.com/in/adikmr/)