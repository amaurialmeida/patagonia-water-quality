# 💧 Patagonia Water Quality Monitoring — Chile & Argentina

[![Streamlit App](https://img.shields.io/badge/Streamlit-Live_App-FF4B4B?logo=streamlit&logoColor=white)](https://patagonia-water-quality.streamlit.app/)
[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Languages](https://img.shields.io/badge/Languages-10-2ea44f)](#)
[![License: Academic](https://img.shields.io/badge/License-Academic-blue.svg)]()
[![Status](https://img.shields.io/badge/Status-Active-brightgreen)]()

🌐 **Languages:** English | [Português](README.pt-BR.md) | [Español](README.es.md) — the app itself speaks 10 languages (see below).

**Independent Field Research — Water Quality Monitoring & Analysis**
Chilean & Argentine Patagonia · 2019–2024 (dataset) · Nov 2024–Oct 2025 (field research) · Updated Nov 2026
**Author:** Amauri Almeida de Souza Junior

---

## ❓ Research Question

> "Do the rivers of Chilean and Argentine Patagonia still show exceptional water quality despite tourism pressure, climate change and regional agricultural activity, and how does 2024–2025 field research confirm or challenge that perception?"

**Answer:** Largely yes. The **18 stations** have an average Water Quality Index (WQI/IQA) of **87/100**, helped by glacial origin, cold water (~7.5 °C) that curbs pathogens, and low industrial pressure. Signs of pressure appear in urban and river-mouth stretches.

---

## 📊 Data Summary

| Indicator | Value |
|---|---|
| Stations | 18 (13 Chile · 5 Argentina), 9 basins |
| Average WQI (2024) | 87/100 (Chile ≈ 89 · Argentina ≈ 84) |
| Highest | Beagle Channel, Puerto Williams (PA-17): 97 |
| Lowest | Río Primero, Punta Arenas (PA-18): 72 ("Regular") |
| Classes | Excellent ≥ 90 · Good 75–89 · Regular 52–74 · Poor < 52 |
| Dataset span | 2019–2024 |
| Field research | Nov 2024 – Oct 2025 (11 months) |

---

## 🔵 Key Findings

- **Average WQI 87/100**, above the references cited in the project (≈ 65 for European rivers, ≈ 58 for Southeast-Brazil rivers; indicative values, not a homogeneous methodology).
- **Chile above Argentina:** Chilean basins (Serrano, Verde, Chico, Las Chinas…) ≈ 89 vs. Argentine ones (Gallegos, Coyle) ≈ 84, associated with extensive ranching and lower rural sanitation.
- **The two extremes:** Beagle Channel (97) vs. Río Primero in Punta Arenas (72), the clearest urban-pressure signal.
- **Temperature as a protective factor:** ≈ 7.5 °C naturally inhibits coliforms and pathogens; warming could erode that advantage.
- **Long-term pressure:** expanding salmon farming in Chilean channels; the Serrano basin still scores 89–92.

---

## 🔬 Methodology

1. **Baseline per station:** WQI values from cited datasets (PatagoniaMet for Chile; Red Ecofluvial Patagonia, INTA, for Argentina).
2. **Parameters:** pH, dissolved oxygen, turbidity, water temperature per station.
3. **WQI:** Σ(qᵢ·wᵢ)/Σwᵢ with weights pH 0.12 · DO 0.17 · turbidity 0.08 · temperature 0.10; ranges adapted from CETESB/ANA to subantarctic rivers.
4. **Series and comparisons:** yearly evolution per station, monthly parameter profile, radar and basin/country comparisons.
5. **Field observation:** 11 months (Nov 2024–Oct 2025), noting transparency, colour and behaviour of water bodies.

---

## 🖥️ Dashboard Overview

Eight tabs: **Map & Analysis** (18 stations coloured by class) · **Methodology & Pipeline** · **What We Found** · **Field Research** (photos from five locations) · **Trends** (2019–2024) · **Parameters** (pH, DO, turbidity, temperature) · **Raw Data** (table with CSV export) · **Sources & Credits**.

---

## 🌐 10 native languages

Português (`pt`) · English (`en`) · Italiano (`it`) · Español (`es`) · Français (`fr`) · Deutsch (`de`) · 中文 (`zh`) · العربية (`ar`) · Ελληνικά (`el`) · Afrikaans (`af`)

Language selector at the top of the app; the choice is kept in the URL (`?lang=xx`). Arabic is rendered right-to-left and number formats follow each language. All texts live in `translations.py`.

---

## ⚠️ Known Limitations / Transparency

- **On-screen notices:** charts built from illustrative or hand-entered data now carry a short note (ℹ️) in all 10 languages, so visitors do not have to open the README to know.
- **Simulated series:** only each station's baseline WQI comes from the cited sources. The monthly and yearly series in the charts, and the pH, dissolved oxygen, turbidity and temperature per station, are **generated (seeded random walk) around those baselines for illustration**; they are not independent measurements. The **comparison radar** is also illustrative: its IQA axis comes from the simulated series and the pH, DO, turbidity and temperature axes are randomly drawn values.
- **The app uses the 18-station list PA-01…PA-18 defined in `app.py`.** `data/stations.csv` is not read by the app, lists other stations and averages ≈ 81; treat it as a legacy file.
- **Earlier README figure:** the Chile average was given as 91; the app's stations give ≈ 89 (13 Chilean stations) vs. ≈ 84 (5 Argentine).
- **WQI method:** weights and ranges are an adaptation of CETESB/ANA, not an official Chilean or Argentine index.
- **Comparisons** with European and Brazilian rivers are indicative only. The dashboard is an exploration and communication tool, not a monitoring system.

---

## 🛠️ Tech Stack

Python 3.11 · Streamlit · Folium + streamlit-folium · Plotly (bars, lines, radar) · Pandas / NumPy

---

## 📁 Repository Structure

```
patagonia-water-quality/
├── app.py              # Dashboard (8 tabs, 10 languages)
├── translations.py     # All texts in 10 languages
├── requirements.txt
├── data/stations.csv   # NOT used by the app (see limitations)
├── README.md · README.pt-BR.md · README.es.md
└── assets/             # Field photos
```

---

## 🚀 Run Locally

```bash
git clone https://github.com/amaurialmeida/patagonia-water-quality.git
cd patagonia-water-quality
pip install -r requirements.txt
streamlit run app.py
```

🔗 **Live app:** [patagonia-water-quality.streamlit.app](https://patagonia-water-quality.streamlit.app/)

---

## 📚 References

- PatagoniaMet — *Scientific Data*, Nature (2023).
- Red Ecofluvial Patagonia — INTA / Secretaría de Ambiente (Argentina).
- Miserendino et al. (2008) — *Water, Air & Soil Pollution*.
- CETESB/ANA — WQI methodology, adapted.
- GRDC · IPCC AR6 (2023).

## 🔗 Academic / Professional Links

| Platform | Link |
|---|---|
| Lattes | http://lattes.cnpq.br/9545242042800090 |
| Escavador | https://www.escavador.com/sobre/8577779/amauri-almeida-de-souza-junior |

## 🌿 Environmental Portfolio

Part of the author's environmental research portfolio: 🔗 [amaurialmeida.github.io/environmental-portfolio](https://amaurialmeida.github.io/environmental-portfolio)

---

© 2024–2026 · Amauri Almeida de Souza Junior · Independent Field Research · Portfolio Project
