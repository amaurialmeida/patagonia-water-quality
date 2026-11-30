# 💧 Monitoreo de la Calidad del Agua de la Patagonia — Chile y Argentina

[![Streamlit App](https://img.shields.io/badge/Streamlit-Live_App-FF4B4B?logo=streamlit&logoColor=white)](https://patagonia-water-quality.streamlit.app/)
[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Languages](https://img.shields.io/badge/Languages-10-2ea44f)](#)
[![License: Academic](https://img.shields.io/badge/License-Academic-blue.svg)]()
[![Status](https://img.shields.io/badge/Status-Active-brightgreen)]()

🌐 **Idiomas:** [English](README.md) | [Português](README.pt-BR.md) | Español — la app habla 10 idiomas (ver abajo).

**Investigación de campo independiente — monitoreo y análisis de la calidad del agua**
Patagonia chilena y argentina · 2019–2024 (dataset) · nov. 2024–oct. 2025 (campo) · Actualizado en nov. 2026
**Autor:** Amauri Almeida de Souza Junior

---

## ❓ Pregunta de investigación

> "¿Los ríos de la Patagonia chilena y argentina siguen mostrando una calidad de agua excepcional pese a la presión turística, el cambio climático y la actividad agrícola regional, y cómo la investigación de campo 2024–2025 confirma o desafía esa percepción?"

**Respuesta:** en gran medida sí. Las **18 estaciones** tienen un Índice de Calidad del Agua (ICA) medio de **87/100**, favorecido por el origen glaciar, el agua fría (~7,5 °C), que frena patógenos, y la baja presión industrial. Las señales de presión aparecen en tramos urbanos y de desembocadura.

---

## 📊 Resumen de datos

| Indicador | Valor |
|---|---|
| Estaciones | 18 (13 Chile · 5 Argentina), 9 cuencas |
| ICA medio (2024) | 87/100 (Chile ≈ 89 · Argentina ≈ 84) |
| Más alto | Canal Beagle, Puerto Williams (PA-17): 97 |
| Más bajo | Río Primero, Punta Arenas (PA-18): 72 ("Regular") |
| Clases | Excelente ≥ 90 · Bueno 75–89 · Regular 52–74 · Malo < 52 |
| Período del dataset | 2019–2024 |
| Investigación de campo | nov. 2024 – oct. 2025 (11 meses) |

---

## 🔵 Hallazgos principales

- **ICA medio de 87/100**, por encima de las referencias citadas en el proyecto (≈ 65 en ríos europeos y ≈ 58 en ríos del sudeste de Brasil; valores indicativos, sin metodología homogénea).
- **Chile por encima de Argentina:** cuencas chilenas (Serrano, Verde, Chico, Las Chinas…) ≈ 89 vs. argentinas (Gallegos, Coyle) ≈ 84, asociado a ganadería extensiva y menor saneamiento rural.
- **Los dos extremos:** Canal Beagle (97) vs. Río Primero en Punta Arenas (72), la señal más clara de presión urbana.
- **La temperatura como factor protector:** ≈ 7,5 °C inhibe naturalmente coliformes y patógenos; el calentamiento puede erosionar esa ventaja.
- **Presión a largo plazo:** expansión de la salmonicultura en canales chilenos; la cuenca del Serrano aún puntúa 89–92.

---

## 🔬 Metodología

1. **Línea base por estación:** valores de ICA de datasets citados (PatagoniaMet para Chile; Red Ecofluvial Patagonia, INTA, para Argentina).
2. **Parámetros:** pH, oxígeno disuelto, turbidez y temperatura del agua por estación.
3. **ICA:** Σ(qᵢ·wᵢ)/Σwᵢ con pesos pH 0,12 · OD 0,17 · turbidez 0,08 · temperatura 0,10; rangos adaptados de CETESB/ANA a ríos subantárticos.
4. **Series y comparaciones:** evolución anual por estación, perfil mensual de parámetros, radar y comparaciones entre cuencas y países.
5. **Observación de campo:** 11 meses (nov. 2024–oct. 2025), con registro de transparencia, color y comportamiento de los cuerpos de agua.

---

## 🖥️ Resumen del tablero

Ocho pestañas: **Mapa y Análisis** (18 estaciones coloreadas por clase) · **Metodología y Pipeline** · **Qué encontramos** · **Investigación de campo** (fotos de cinco lugares) · **Tendencias** (2019–2024) · **Parámetros** (pH, OD, turbidez, temperatura) · **Datos brutos** (tabla con exportación CSV) · **Fuentes y créditos**.

---

## 🌐 10 idiomas nativos

Português (`pt`) · English (`en`) · Italiano (`it`) · Español (`es`) · Français (`fr`) · Deutsch (`de`) · 中文 (`zh`) · العربية (`ar`) · Ελληνικά (`el`) · Afrikaans (`af`)

Selector de idioma en la parte superior de la app; la elección se guarda en la URL (`?lang=xx`). El árabe se muestra de derecha a izquierda y los formatos numéricos siguen a cada idioma. Todos los textos están en `translations.py`.

---

## ⚠️ Limitaciones conocidas / Transparencia

- **Avisos en pantalla:** los gráficos hechos con datos ilustrativos o ingresados a mano ahora llevan una nota breve (ℹ️) en los 10 idiomas, para que el visitante no tenga que abrir el README para saberlo.
- **Series simuladas:** solo el ICA base de cada estación proviene de las fuentes citadas. Las series mensuales y anuales de los gráficos, y el pH, oxígeno disuelto, turbidez y temperatura por estación, se **generan (random walk con semilla) alrededor de esas bases con fines ilustrativos**; no son mediciones independientes. El **radar comparativo** también es ilustrativo: su eje ICA proviene de la serie simulada y los ejes pH, OD, turbidez y temperatura son valores sorteados.
- **La app usa la lista de 18 estaciones PA-01…PA-18 definida en `app.py`.** `data/stations.csv` no lo lee la app, lista otras estaciones y tiene media ≈ 81; trátelo como archivo heredado.
- **Cifra del README anterior:** el promedio de Chile figuraba como 91; las estaciones de la app dan ≈ 89 (13 chilenas) vs. ≈ 84 (5 argentinas).
- **Método del ICA:** pesos y rangos son una adaptación de CETESB/ANA, no un índice oficial chileno o argentino.
- **Las comparaciones** con ríos europeos y brasileños son solo indicativas. El tablero es una herramienta de exploración y comunicación, no un sistema de monitoreo.

---

## 🛠️ Tecnologías

Python 3.11 · Streamlit · Folium + streamlit-folium · Plotly (bars, lines, radar) · Pandas / NumPy

---

## 📁 Estructura del repositorio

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

## 🚀 Ejecutar localmente

```bash
git clone https://github.com/amaurialmeida/patagonia-water-quality.git
cd patagonia-water-quality
pip install -r requirements.txt
streamlit run app.py
```

🔗 **App en vivo:** [patagonia-water-quality.streamlit.app](https://patagonia-water-quality.streamlit.app/)

---

## 📚 Referencias

- PatagoniaMet — *Scientific Data*, Nature (2023).
- Red Ecofluvial Patagonia — INTA / Secretaría de Ambiente (Argentina).
- Miserendino et al. (2008) — *Water, Air & Soil Pollution*.
- CETESB/ANA — metodología de ICA, adaptada.
- GRDC · IPCC AR6 (2023).

## 🔗 Enlaces académicos / profesionales

| Plataforma | Enlace |
|---|---|
| Lattes | http://lattes.cnpq.br/9545242042800090 |
| Escavador | https://www.escavador.com/sobre/8577779/amauri-almeida-de-souza-junior |

## 🌿 Portafolio ambiental

Parte del portafolio de investigación ambiental del autor: 🔗 [amaurialmeida.github.io/environmental-portfolio](https://amaurialmeida.github.io/environmental-portfolio)

---

© 2024–2026 · Amauri Almeida de Souza Junior · Investigación de campo independiente · Proyecto de portafolio
