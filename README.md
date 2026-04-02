# 📊 Formação Power BI Analyst — Desafio de Projeto DIO

Projeto desenvolvido como parte da **Formação Power BI Analyst** da [DIO](https://www.dio.me/ ), com foco na construção de relatórios interativos utilizando o dataset financeiro de amostra (*Sample Financial*).

---

## 📁 Estrutura do Projeto

```
├── desafio_power_bi.pbix   # Arquivo principal do relatório Power BI
├── 01.pdf                  # Print da Página 1 — Sales Report
├── 02.pdf                  # Print da Página 2 — Report de Lucro Detalhado
└── README.md
```

---

## 📄 Relatórios

### Página 1 — Sales Report

Visão geral de vendas com filtro de período (setembro/2013 a dezembro/2014).

**KPIs exibidos:**
| Indicador | Valor |
|---|---|
| Total de Vendas | 118,73 Mi |
| Unidades Vendidas | 1,13 Mi |
| Soma de Discounts | 9,21 Mi |
| Soma de COGS | 101,83 Mi |

**Visuais:**
- 📈 **Linha — Soma de Sales por Mês:** tendência de crescimento acentuado a partir de agosto, com pico em outubro/novembro.
- 🥧 **Pizza — Sales x Segmento:** Government lidera com 44,22%, seguido de Channel Partners (35,74%) e Enterprise (16,52%).
- 📊 **Barras — Sales x Produto:** Paseo é o produto mais vendido, seguido de VTT, Velo, Amarilla, Montana e Carretera.
- 📉 **Área — Sales x Country:** visualização geográfica das vendas por país (Canada, France, Germany, Mexico, United States).

---

### Página 2 — Report de Lucro Detalhado

Análise aprofundada do lucro, com filtros por Ano e Country, e decomposição por produto, segmento e trimestre.

**KPI principal:**
| Indicador | Valor |
|---|---|
| Soma de Profit (Total) | 16.893.702,26 |

**Destaques por país (2013):**
| País | Profit |
|---|---|
| France | 811.332,17 |
| Germany | 1.118.219,47 |
| Canada | 803.671,78 |
| Mexico | 592.670,26 |
| United States | 552.570,83 |

**Visuais:**
- 📊 **Barras + Linha — Profit por Produto:** Paseo é o produto com maior lucro, seguido de VTT e Amarilla.
- 🟩 **Treemap — Profit por Segmento:** Government e Small Business são os segmentos mais lucrativos.
- 🌊 **Cascata (Waterfall) — Profit por Trimestre:** crescimento progressivo ao longo dos trimestres, com o Q4 representando o maior volume acumulado.
- 🗓️ **Decomposition Tree / Matriz — Ano × Country:** drill-down de lucro por ano e país, com variação entre 2013 (3,87 Mi) e 2014 (13,01 Mi).

---

## 🗄️ Dataset

- **Nome:** Sample Financial
- **Fonte:** [github.com/julianazanelatto/power_bi_analyst](https://github.com/julianazanelatto/power_bi_analyst )
- **Campos principais:** Sales, Units Sold, Profit, Discounts, COGS, Country, Segment, Product, Date

---

## 🛠️ Ferramentas Utilizadas

- [Power BI Desktop](https://powerbi.microsoft.com/ )
- Dataset Sample Financial (Excel)

---

## ✅ Requisitos Atendidos

- [x] Página 1 replicada conforme modelo — Sales Report com KPIs, gráfico de linha, pizza, barras e área
- [x] Página 2 replicada conforme modelo — Report de Lucro Detalhado com waterfall, treemap e matriz
- [x] Visuais de mapa com diferenciação de cor por país
- [x] Gráfico de pizza na página adicional
- [x] Arquivo consolidado em um único `.pbix`

---

## 👤 Autor

Desenvolvido por **Andre** como parte da trilha de aprendizado em análise de dados com Power BI.
