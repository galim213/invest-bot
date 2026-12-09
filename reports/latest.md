# Reporte diario de inversión (simulado) — 2026-12-09

> ⚠️ **Simulación educativa con dinero ficticio.** No es asesoría financiera real ni una recomendación de inversión. No constituye asesoría financiera.

## Resumen combinado (core + satellite)

- Capital inicial total: $1000.00
- Valor total hoy: **$977.20**
- P&L acumulado: $-22.80 (-2.28%)
- Core (70%, largo plazo): $702.03 (+0.29%) | Satellite (30%, técnico): $275.17 (-8.28%)

**Régimen de mercado: BAJISTA** (benchmark vs su SMA200) — _solo informativo, no bloquea trades del satellite: lo probamos como filtro y empeoró el resultado fuera de muestra (ver validación multi-régimen)._

## Panorama de riesgo macro (contexto, no predicción)

- **VIX**: 22.17 — ELEVADO (Por encima del promedio histórico (~15-20).) Variación 10d: -4.6 pts.
- **Curva de rendimientos (10 años vs 3 meses)**: +0.69 pts — normal (sin inversión).
- **Spread de crédito (proxy HYG vs LQD, 20d)**: -1.02 pts — normal.
- **Índice dólar (DXY)**: 104.57 (variación 10d: +0.90)

## 🏛️ Core — largo plazo, dividendos (70% del capital)

Comprado una sola vez, en partes iguales, en empresas de calidad con dividendo real. No se tradea con señales técnicas diarias — la lógica acá es "ser dueño y aguantar", no "adivinar el próximo movimiento".

| Ticker | Sector | Shares | Costo prom. | Precio actual | Valor total | % del sleeve | P&L no realizado | Último dividendo (de la empresa) | Cobrado este año | Cobrado desde el inicio |
|---|---|---|---|---|---|---|---|---|---|---|
| JNJ | Health Care | 0.270 | $259.61 | $264.71 | $71.37 | 10.2% | $1.37 (+1.96%) | $1.3400/acción (2026-11-24) | $0.00 | $0.00 |
| PG | Consumer Staples | 0.442 | $158.20 | $176.33 | $78.02 | 11.1% | $8.02 (+11.46%) | $1.0890/acción (2026-10-23) | $0.00 | $0.00 |
| KO | Consumer Staples | 0.755 | $92.72 | $95.81 | $72.33 | 10.3% | $2.33 (+3.32%) | $0.5300/acción (2026-12-01) | $0.00 | $0.00 |
| XOM | Energy | 0.395 | $177.30 | $162.58 | $64.19 | 9.1% | $-5.81 (-8.30%) | $1.0700/acción (2026-11-16) | $0.00 | $0.00 |
| CVX | Energy | 0.311 | $224.78 | $211.93 | $66.00 | 9.4% | $-4.00 (-5.72%) | $1.7800/acción (2026-11-18) | $0.00 | $0.00 |
| JPM | Financials | 0.209 | $335.73 | $311.63 | $64.98 | 9.3% | $-5.02 (-7.18%) | $1.6500/acción (2026-10-06) | $0.00 | $0.00 |
| MSFT | Information Technology | 0.131 | $532.73 | $456.30 | $59.96 | 8.5% | $-10.04 (-14.35%) | $0.9800/acción (2026-11-19) | $0.00 | $0.00 |
| V | Financials | 0.172 | $406.96 | $440.45 | $75.76 | 10.8% | $5.76 (+8.23%) | $0.7800/acción (2026-11-10) | $0.00 | $0.00 |
| LMT | Industrials | 0.127 | $549.38 | $623.90 | $79.49 | 11.3% | $9.49 (+13.56%) | $3.6000/acción (2026-12-01) | $0.00 | $0.00 |
| TXN | Information Technology | 0.249 | $279.65 | $280.79 | $69.93 | 10.0% | $0.28 (+0.41%) | $1.5200/acción (2026-10-30) | $0.00 | $0.00 |

**Dividendos acumulados desde el inicio: $0.00**

## 🛰️ Satellite — técnico, corto/mediano plazo (30% del capital)

El motor multi-factor sobre el S&P 500 completo (SMA, momentum, RSI). ⚠️ Esta porción **no tiene edge validado fuera de muestra** — ver `GRADUATION_CRITERIA.md`. Es la parte de aprendizaje/experimentación, con riesgo acotado al 30% del capital.

| Ticker | Sector | Shares | Costo prom. | Precio actual | Valor total | % del sleeve | P&L no realizado |
|---|---|---|---|---|---|---|---|
| TMO | Health Care | 0.114 | $690.08 | $693.86 | $79.42 | 28.9% | $0.43 (+0.55%) |
| CRL | Health Care | 0.062 | $339.66 | $340.58 | $21.16 | 7.7% | $0.06 (+0.27%) |
| MAR | Consumer Discretionary | 0.027 | $396.80 | $426.03 | $11.35 | 4.1% | $0.78 (+7.37%) |
| J | Industrials | 0.327 | $154.68 | $152.50 | $49.83 | 18.1% | $-0.71 (-1.41%) |
| ALL | Financials | 0.038 | $268.70 | $264.43 | $9.98 | 3.6% | $-0.16 (-1.59%) |
| CVNA | Consumer Discretionary | 0.566 | $76.03 | $76.03 | $43.06 | 15.6% | $0.00 (0.00%) |
| NCLH | Consumer Discretionary | 1.385 | $18.98 | $18.98 | $26.29 | 9.6% | $0.00 (0.00%) |
| APP | Communication Services | 0.023 | $439.25 | $439.25 | $10.17 | 3.7% | $0.00 (0.00%) |
| HAS | Consumer Discretionary | 0.085 | $119.69 | $119.69 | $10.17 | 3.7% | $0.00 (0.00%) |

### Concentración y correlación (informativo)

- Posiciones: 9 · N efectivo por peso (1/HHI): **5.59**
- Correlación promedio entre posiciones (retornos diarios, últimas 60 ruedas): **0.19** → N efectivo ajustado por correlación: **2.96**
- Por sector: Health Care 38% · Consumer Discretionary 35% · Industrials 19% · Communication Services 4% · Financials 4%

_Solo mide el riesgo; no cambia decisiones. Un tope sectorial y otras formas de diversificar ya se probaron y empeoraron el resultado fuera de muestra (ver `GRADUATION_CRITERIA.md`)._

### Movimientos ejecutados hoy

- **VENTA ISRG** — 0.221 shares a $406.95 ($90.02). _Señal técnica de venta (score -35): Tendencia de corto plazo bajista: SMA20 (424.62) por debajo de SMA50 (429.83). Precio por debajo de la media de 200 días: contexto de fondo bajista. Momentum 10d: -6.3%. RSI 44: zona neutral._
- **COMPRA CVNA** — 0.566 shares a $76.03 ($43.06). _Señal técnica de compra (score 76): Tendencia de corto plazo alcista: SMA20 (71.15) por encima de SMA50 (66.98). Precio por encima de la media de 200 días: contexto de fondo alcista. Momentum 10d: 15.3%. RSI 57: zona neutral._
- **COMPRA NCLH** — 1.385 shares a $18.98 ($26.29). _Señal técnica de compra (score 76): Tendencia de corto plazo alcista: SMA20 (17.92) por encima de SMA50 (16.84). Precio por encima de la media de 200 días: contexto de fondo alcista. Momentum 10d: 11.0%. RSI 57: zona neutral._
- **COMPRA APP** — 0.023 shares a $439.25 ($10.17). _Señal técnica de compra (score 73): Tendencia de corto plazo alcista: SMA20 (399.11) por encima de SMA50 (329.44). Precio por encima de la media de 200 días: contexto de fondo alcista. Momentum 10d: 15.3%. RSI 61: zona neutral._
- **COMPRA HAS** — 0.085 shares a $119.69 ($10.17). _Señal técnica de compra (score 69): Tendencia de corto plazo alcista: SMA20 (115.20) por encima de SMA50 (109.70). Precio por encima de la media de 200 días: contexto de fondo alcista. Momentum 10d: 6.6%. RSI 52: zona neutral._

### Señales destacadas (top 15 + posiciones abiertas, de 503 tickers evaluados)

| Ticker | Sector | Score | Señal | Precio | Motivo principal |
|---|---|---|---|---|---|
| CVNA | Consumer Discretionary | 76 | BUY | $76.03 | Tendencia de corto plazo alcista: SMA20 (71.15) por encima de SMA50 (66.98). |
| NCLH | Consumer Discretionary | 76 | BUY | $18.98 | Tendencia de corto plazo alcista: SMA20 (17.92) por encima de SMA50 (16.84). |
| APP | Communication Services | 73 | BUY | $439.25 | Tendencia de corto plazo alcista: SMA20 (399.11) por encima de SMA50 (329.44). |
| CDW | Information Technology | 73 | BUY | $182.35 | Tendencia de corto plazo alcista: SMA20 (172.91) por encima de SMA50 (159.92). |
| HAS | Consumer Discretionary | 69 | BUY | $119.69 | Tendencia de corto plazo alcista: SMA20 (115.20) por encima de SMA50 (109.70). |
| GEN | Information Technology | 68 | BUY | $32.59 | Tendencia de corto plazo alcista: SMA20 (30.66) por encima de SMA50 (27.45). |
| BIIB | Health Care | 67 | BUY | $300.62 | Tendencia de corto plazo alcista: SMA20 (267.05) por encima de SMA50 (250.17). |
| CHTR | Communication Services | 65 | BUY | $181.09 | Tendencia de corto plazo alcista: SMA20 (146.05) por encima de SMA50 (125.03). |
| STZ | Consumer Staples | 65 | BUY | $144.59 | Tendencia de corto plazo alcista: SMA20 (143.20) por encima de SMA50 (135.07). |
| TTWO | Communication Services | 65 | BUY | $239.65 | Tendencia de corto plazo alcista: SMA20 (225.76) por encima de SMA50 (213.12). |
| TKO | Communication Services | 65 | BUY | $213.51 | Tendencia de corto plazo alcista: SMA20 (196.40) por encima de SMA50 (186.53). |
| CMG | Consumer Discretionary | 64 | BUY | $40.35 | Tendencia de corto plazo alcista: SMA20 (37.17) por encima de SMA50 (33.66). |
| FDXF | Industrials | 64 | BUY | $122.43 | Tendencia de corto plazo alcista: SMA20 (126.39) por encima de SMA50 (119.87). |
| CLX | Consumer Staples | 62 | BUY | $114.03 | Tendencia de corto plazo alcista: SMA20 (109.45) por encima de SMA50 (96.28). |
| DIS | Communication Services | 62 | BUY | $133.18 | Tendencia de corto plazo alcista: SMA20 (124.94) por encima de SMA50 (116.22). |
| MAR | Consumer Discretionary | 57 | BUY | $426.03 | Tendencia de corto plazo alcista: SMA20 (422.15) por encima de SMA50 (401.48). |
| ALL | Financials | 46 | BUY | $264.43 | Tendencia de corto plazo alcista: SMA20 (266.37) por encima de SMA50 (253.17). |
| J | Industrials | 41 | BUY | $152.50 | Tendencia de corto plazo alcista: SMA20 (153.22) por encima de SMA50 (148.43). |
| CRL | Health Care | 35 | BUY | $340.58 | Tendencia de corto plazo alcista: SMA20 (340.59) por encima de SMA50 (330.93). |
| TMO | Health Care | 17 | HOLD | $693.86 | Tendencia de corto plazo alcista: SMA20 (694.20) por encima de SMA50 (687.09). |
| ARE | Real Estate | -51 | SELL | $38.16 | Tendencia de corto plazo bajista: SMA20 (41.77) por debajo de SMA50 (42.94). |
| APTV | Consumer Discretionary | -51 | SELL | $36.73 | Tendencia de corto plazo bajista: SMA20 (37.70) por debajo de SMA50 (41.12). |
| FSLR | Information Technology | -52 | SELL | $145.52 | Tendencia de corto plazo bajista: SMA20 (153.30) por debajo de SMA50 (168.91). |
| BA | Industrials | -53 | SELL | $161.41 | Tendencia de corto plazo bajista: SMA20 (166.73) por debajo de SMA50 (176.61). |
| TRMB | Information Technology | -53 | SELL | $54.32 | Tendencia de corto plazo bajista: SMA20 (54.53) por debajo de SMA50 (57.96). |
| DVA | Health Care | -55 | SELL | $161.27 | Tendencia de corto plazo bajista: SMA20 (165.24) por debajo de SMA50 (175.98). |
| ROST | Consumer Discretionary | -55 | SELL | $194.46 | Tendencia de corto plazo bajista: SMA20 (216.55) por debajo de SMA50 (225.36). |
| LRCX | Information Technology | -56 | SELL | $188.62 | Tendencia de corto plazo bajista: SMA20 (203.72) por debajo de SMA50 (243.13). |
| WSM | Consumer Discretionary | -60 | SELL | $187.82 | Tendencia de corto plazo bajista: SMA20 (218.03) por debajo de SMA50 (236.47). |
| NOW | Information Technology | -66 | SELL | $84.34 | Tendencia de corto plazo bajista: SMA20 (91.55) por debajo de SMA50 (116.23). |
| FIS | Financials | -68 | SELL | $24.81 | Tendencia de corto plazo bajista: SMA20 (27.08) por debajo de SMA50 (31.59). |
| ADBE | Information Technology | -70 | SELL | $209.04 | Tendencia de corto plazo bajista: SMA20 (227.17) por debajo de SMA50 (238.43). |
| CRM | Information Technology | -70 | SELL | $175.29 | Tendencia de corto plazo bajista: SMA20 (193.68) por debajo de SMA50 (217.25). |
| ORCL | Information Technology | -71 | SELL | $99.18 | Tendencia de corto plazo bajista: SMA20 (109.90) por debajo de SMA50 (122.90). |
| NVDA | Information Technology | -75 | SELL | $131.74 | Tendencia de corto plazo bajista: SMA20 (149.82) por debajo de SMA50 (188.66). |

#### Detalle de razonamiento (señales destacadas)

**CVNA** (score 76, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (71.15) por encima de SMA50 (66.98).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 15.3%.
  - RSI 57: zona neutral.
**NCLH** (score 76, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (17.92) por encima de SMA50 (16.84).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 11.0%.
  - RSI 57: zona neutral.
**APP** (score 73, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (399.11) por encima de SMA50 (329.44).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 15.3%.
  - RSI 61: zona neutral.
**CDW** (score 73, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (172.91) por encima de SMA50 (159.92).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 11.5%.
  - RSI 61: zona neutral.
**HAS** (score 69, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (115.20) por encima de SMA50 (109.70).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 6.6%.
  - RSI 52: zona neutral.
**GEN** (score 68, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (30.66) por encima de SMA50 (27.45).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 8.8%.
  - RSI 63: zona neutral.
**BIIB** (score 67, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (267.05) por encima de SMA50 (250.17).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 11.7%.
  - RSI 71: sobrecompra, riesgo de corrección.
**CHTR** (score 65, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (146.05) por encima de SMA50 (125.03).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 33.3%.
  - RSI 75: sobrecompra, riesgo de corrección.
**STZ** (score 65, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (143.20) por encima de SMA50 (135.07).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 5.3%.
  - RSI 52: zona neutral.
**TTWO** (score 65, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (225.76) por encima de SMA50 (213.12).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 8.7%.
  - RSI 68: zona neutral.
**TKO** (score 65, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (196.40) por encima de SMA50 (186.53).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 12.7%.
  - RSI 75: sobrecompra, riesgo de corrección.
**CMG** (score 64, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (37.17) por encima de SMA50 (33.66).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 8.9%.
  - RSI 71: sobrecompra, riesgo de corrección.
**FDXF** (score 64, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (126.39) por encima de SMA50 (119.87).
  - Momentum 10d: 6.5%.
  - RSI 42: zona neutral.
**CLX** (score 62, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (109.45) por encima de SMA50 (96.28).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 6.7%.
  - RSI 64: zona neutral.
**DIS** (score 62, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (124.94) por encima de SMA50 (116.22).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 8.7%.
  - RSI 74: sobrecompra, riesgo de corrección.
**MAR** (score 57, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (422.15) por encima de SMA50 (401.48).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 2.4%.
  - RSI 51: zona neutral.
**ALL** (score 46, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (266.37) por encima de SMA50 (253.17).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -1.8%.
  - RSI 48: zona neutral.
**J** (score 41, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (153.22) por encima de SMA50 (148.43).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 0.6%.
  - RSI 45: zona neutral.
**CRL** (score 35, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (340.59) por encima de SMA50 (330.93).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 1.3%.
  - RSI 53: zona neutral.
**TMO** (score 17, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (694.20) por encima de SMA50 (687.09).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -0.3%.
  - RSI 50: zona neutral.
**ARE** (score -51, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (41.77) por debajo de SMA50 (42.94).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -9.1%.
  - RSI 36: zona neutral.
**APTV** (score -51, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (37.70) por debajo de SMA50 (41.12).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -1.9%.
  - RSI 42: zona neutral.
**FSLR** (score -52, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (153.30) por debajo de SMA50 (168.91).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -1.7%.
  - RSI 45: zona neutral.
**BA** (score -53, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (166.73) por debajo de SMA50 (176.61).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -1.3%.
  - RSI 48: zona neutral.
**TRMB** (score -53, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (54.53) por debajo de SMA50 (57.96).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -0.5%.
  - RSI 52: zona neutral.
**DVA** (score -55, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (165.24) por debajo de SMA50 (175.98).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -1.8%.
  - RSI 49: zona neutral.
**ROST** (score -55, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (216.55) por debajo de SMA50 (225.36).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -13.8%.
  - RSI 23: sobreventa, posible rebote.
**LRCX** (score -56, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (203.72) por debajo de SMA50 (243.13).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -3.7%.
  - RSI 42: zona neutral.
**WSM** (score -60, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (218.03) por debajo de SMA50 (236.47).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -12.2%.
  - RSI 6: sobreventa, posible rebote.
**NOW** (score -66, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (91.55) por debajo de SMA50 (116.23).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -8.1%.
  - RSI 36: zona neutral.
**FIS** (score -68, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (27.08) por debajo de SMA50 (31.59).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -8.6%.
  - RSI 37: zona neutral.
**ADBE** (score -70, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (227.17) por debajo de SMA50 (238.43).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -9.9%.
  - RSI 37: zona neutral.
**CRM** (score -70, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (193.68) por debajo de SMA50 (217.25).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -9.3%.
  - RSI 37: zona neutral.
**ORCL** (score -71, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (109.90) por debajo de SMA50 (122.90).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -9.4%.
  - RSI 38: zona neutral.
**NVDA** (score -75, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (149.82) por debajo de SMA50 (188.66).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -15.1%.
  - RSI 42: zona neutral.

---
_Generado automáticamente el 2026-12-09T20:06:55.845Z. Fuente de datos: Yahoo Finance (público, retrasado). No constituye asesoría financiera._
## Análisis cualitativo de cierre (agente con búsqueda web)

Las búsquedas web no devolvieron cobertura publicada del cierre del 2026-12-09. Lo último verificable es la sesión del 2026-12-08: S&P 500 -1,20% (7.209,54), Nasdaq -1,69% (23.777,27) y Dow -0,75% (50.378,31), con tecnología a la baja (Nvidia demoró su reporte trimestral; Tesla cortó negociaciones con SpaceX). El régimen BAJISTA y el VIX en 22,17 de este reporte son coherentes con ese contexto, pero no pude confirmar qué explicó el movimiento de hoy.

### Core (largo plazo)

No se encontró noticia fechada hoy para ningún ticker del core (MSFT y XOM/CVX incluidos: solo salieron artículos viejos o sin fecha confiable), así que no se los comenta. Dato interno relevante: research-notes marca para JNJ un gatillo de venta (payout ratio por encima de 100% haría insostenible el dividendo); no hay noticia que lo confirme ni lo contradiga hoy.

### Satellite (técnico)

Sin noticias relevantes encontradas para los tickers destacados (CVNA, NCLH, APP, CDW, HAS). La venta de ISRG de hoy es puramente técnica (SMA20 bajo SMA50, momentum 10d -6,3%).

### Fuentes

- [How major US stock indexes fared (La Nación, 7/12/2026)](https://www.lanacion.com.ar/usa/how-major-us-stock-indexes-fared-monday-1272026-nid07122026/)
- [US stocks close lower on Tesla-SpaceX fallout, Nvidia delay (Anadolu)](https://aa.com.tr/en/economy/us-stocks-close-lower-on-tesla-spacex-fallout-nvidia-delay/4151203)

⚠️ Este análisis cualitativo es generado por un agente con búsqueda web, no está validado por backtest, y sigue siendo parte de una simulación 100% educativa — no es asesoría financiera real.
