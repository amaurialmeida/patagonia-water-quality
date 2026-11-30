# 💧 Monitoramento da Qualidade da Água da Patagônia — Chile e Argentina

[![Streamlit App](https://img.shields.io/badge/Streamlit-Live_App-FF4B4B?logo=streamlit&logoColor=white)](https://patagonia-water-quality.streamlit.app/)
[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Languages](https://img.shields.io/badge/Languages-10-2ea44f)](#)
[![License: Academic](https://img.shields.io/badge/License-Academic-blue.svg)]()
[![Status](https://img.shields.io/badge/Status-Active-brightgreen)]()

🌐 **Idiomas:** [English](README.md) | Português | [Español](README.es.md) — o app em si fala 10 idiomas (veja abaixo).

**Pesquisa de campo independente — monitoramento e análise da qualidade da água**
Patagônia chilena e argentina · 2019–2024 (dataset) · nov/2024–out/2025 (campo) · Atualizado em nov/2026
**Autor:** Amauri Almeida de Souza Junior

---

## ❓ Pergunta de pesquisa

> "Os rios da Patagônia chilena e argentina ainda mostram qualidade de água excepcional apesar da pressão turística, das mudanças climáticas e da atividade agrícola regional, e como a pesquisa de campo de 2024–2025 confirma ou desafia essa percepção?"

**Resposta:** em grande parte, sim. As **18 estações** têm Índice de Qualidade da Água (IQA) médio de **87/100**, favorecido pela origem glacial, pela água fria (~7,5 °C), que freia patógenos, e pela baixa pressão industrial. Sinais de pressão aparecem em trechos urbanos e de foz.

---

## 📊 Resumo dos dados

| Indicador | Valor |
|---|---|
| Estações | 18 (13 Chile · 5 Argentina), 9 bacias |
| IQA médio (2024) | 87/100 (Chile ≈ 89 · Argentina ≈ 84) |
| Mais alto | Canal Beagle, Puerto Williams (PA-17): 97 |
| Mais baixo | Río Primero, Punta Arenas (PA-18): 72 ("Regular") |
| Classes | Excelente ≥ 90 · Bom 75–89 · Regular 52–74 · Ruim < 52 |
| Período do dataset | 2019–2024 |
| Pesquisa de campo | nov/2024 – out/2025 (11 meses) |

---

## 🔵 Principais achados

- **IQA médio de 87/100**, acima das referências citadas no projeto (≈ 65 em rios europeus e ≈ 58 em rios do Sudeste do Brasil; valores indicativos, sem metodologia homogênea).
- **Chile acima da Argentina:** bacias chilenas (Serrano, Verde, Chico, Las Chinas…) ≈ 89 vs. argentinas (Gallegos, Coyle) ≈ 84, associado à pecuária extensiva e ao menor saneamento rural.
- **Os dois extremos:** Canal Beagle (97) vs. Río Primero em Punta Arenas (72), o sinal mais claro de pressão urbana.
- **A temperatura como fator de proteção:** ≈ 7,5 °C inibe naturalmente coliformes e patógenos; o aquecimento pode corroer essa vantagem.
- **Pressão de longo prazo:** expansão da salmonicultura nos canais chilenos; a bacia do Serrano ainda pontua 89–92.

---

## 🔬 Metodologia

1. **Linha de base por estação:** valores de IQA de datasets citados (PatagoniaMet para o Chile; Red Ecofluvial Patagonia, INTA, para a Argentina).
2. **Parâmetros:** pH, oxigênio dissolvido, turbidez e temperatura da água por estação.
3. **IQA:** Σ(qᵢ·wᵢ)/Σwᵢ com pesos pH 0,12 · OD 0,17 · turbidez 0,08 · temperatura 0,10; faixas adaptadas de CETESB/ANA para rios subantárticos.
4. **Séries e comparações:** evolução anual por estação, perfil mensal dos parâmetros, radar e comparações entre bacias e países.
5. **Observação de campo:** 11 meses (nov/2024–out/2025), com registro de transparência, cor e comportamento dos corpos d'água.

---

## 🖥️ Visão geral do painel

Oito abas: **Mapa e Análise** (18 estações coloridas por classe) · **Metodologia e Pipeline** · **O que encontramos** · **Pesquisa de campo** (fotos de cinco locais) · **Tendências** (2019–2024) · **Parâmetros** (pH, OD, turbidez, temperatura) · **Dados brutos** (tabela com exportação CSV) · **Fontes e créditos**.

---

## 🌐 10 idiomas nativos

Português (`pt`) · English (`en`) · Italiano (`it`) · Español (`es`) · Français (`fr`) · Deutsch (`de`) · 中文 (`zh`) · العربية (`ar`) · Ελληνικά (`el`) · Afrikaans (`af`)

Seletor de idioma no topo do app; a escolha fica na URL (`?lang=xx`). O árabe é exibido da direita para a esquerda e os formatos numéricos seguem cada idioma. Todos os textos ficam em `translations.py`.

---

## ⚠️ Limitações conhecidas / Transparência

- **Avisos na tela:** os gráficos feitos com dados ilustrativos ou digitados à mão agora trazem uma nota curta (ℹ️) nos 10 idiomas, para o visitante não precisar abrir o README para saber.
- **Séries simuladas:** só o IQA-base de cada estação vem das fontes citadas. As séries mensais e anuais dos gráficos, e o pH, oxigênio dissolvido, turbidez e temperatura por estação, são **geradas (random walk com semente) em torno dessas bases, com fins ilustrativos**; não são medições independentes. O **radar comparativo** também é ilustrativo: o eixo IQA vem da série simulada e os eixos pH, OD, turbidez e temperatura são valores sorteados.
- **O app usa a lista de 18 estações PA-01…PA-18 definida no `app.py`.** O `data/stations.csv` não é lido pelo app, lista outras estações e tem média ≈ 81; trate-o como arquivo legado.
- **Número do README anterior:** a média do Chile aparecia como 91; as estações do app dão ≈ 89 (13 chilenas) vs. ≈ 84 (5 argentinas).
- **Método do IQA:** pesos e faixas são uma adaptação de CETESB/ANA, não um índice oficial chileno ou argentino.
- **As comparações** com rios europeus e brasileiros são apenas indicativas. O painel é uma ferramenta de exploração e comunicação, não um sistema de monitoramento.

---

## 🛠️ Tecnologias

Python 3.11 · Streamlit · Folium + streamlit-folium · Plotly (bars, lines, radar) · Pandas / NumPy

---

## 📁 Estrutura do repositório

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

## 🚀 Executar localmente

```bash
git clone https://github.com/amaurialmeida/patagonia-water-quality.git
cd patagonia-water-quality
pip install -r requirements.txt
streamlit run app.py
```

🔗 **App ao vivo:** [patagonia-water-quality.streamlit.app](https://patagonia-water-quality.streamlit.app/)

---

## 📚 Referências

- PatagoniaMet — *Scientific Data*, Nature (2023).
- Red Ecofluvial Patagonia — INTA / Secretaría de Ambiente (Argentina).
- Miserendino et al. (2008) — *Water, Air & Soil Pollution*.
- CETESB/ANA — metodologia de IQA, adaptada.
- GRDC · IPCC AR6 (2023).

## 🔗 Links acadêmicos / profissionais

| Plataforma | Link |
|---|---|
| Lattes | http://lattes.cnpq.br/9545242042800090 |
| Escavador | https://www.escavador.com/sobre/8577779/amauri-almeida-de-souza-junior |

## 🌿 Portfólio ambiental

Parte do portfólio de pesquisa ambiental do autor: 🔗 [amaurialmeida.github.io/environmental-portfolio](https://amaurialmeida.github.io/environmental-portfolio)

---

© 2024–2026 · Amauri Almeida de Souza Junior · Pesquisa de campo independente · Projeto de portfólio
