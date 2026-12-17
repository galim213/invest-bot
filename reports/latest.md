# Reporte diario de inversión (simulado) — 2026-12-17

> ⚠️ **Simulación educativa con dinero ficticio.** No es asesoría financiera real ni una recomendación de inversión. No constituye asesoría financiera.

## Resumen combinado (core + satellite)

- Capital inicial total: $1000.00
- Valor total hoy: **$946.68**
- P&L acumulado: $-53.32 (-5.33%)
- Core (70%, largo plazo): $673.93 (-3.72%) | Satellite (30%, técnico): $272.76 (-9.08%)

**Régimen de mercado: BAJISTA** (benchmark vs su SMA200) — _solo informativo, no bloquea trades del satellite: lo probamos como filtro y empeoró el resultado fuera de muestra (ver validación multi-régimen)._

## Panorama de riesgo macro (contexto, no predicción)

- **VIX**: 20.27 — ELEVADO (Por encima del promedio histórico (~15-20).) Variación 10d: -1.4 pts.
- **Curva de rendimientos (10 años vs 3 meses)**: +0.70 pts — normal (sin inversión).
- **Spread de crédito (proxy HYG vs LQD, 20d)**: -0.81 pts — normal.
- **Índice dólar (DXY)**: 106.06 (variación 10d: +1.16)

## 🏛️ Core — largo plazo, dividendos (70% del capital)

Comprado una sola vez, en partes iguales, en empresas de calidad con dividendo real. No se tradea con señales técnicas diarias — la lógica acá es "ser dueño y aguantar", no "adivinar el próximo movimiento".

| Ticker | Sector | Shares | Costo prom. | Precio actual | Valor total | % del sleeve | P&L no realizado | Último dividendo (de la empresa) | Cobrado este año | Cobrado desde el inicio |
|---|---|---|---|---|---|---|---|---|---|---|
| JNJ | Health Care | 0.270 | $259.61 | $251.82 | $67.90 | 10.1% | $-2.10 (-3.00%) | $1.3400/acción (2026-11-24) | $0.00 | $0.00 |
| PG | Consumer Staples | 0.442 | $158.20 | $171.70 | $75.97 | 11.3% | $5.97 (+8.53%) | $1.0890/acción (2026-10-23) | $0.00 | $0.00 |
| KO | Consumer Staples | 0.755 | $92.72 | $92.89 | $70.12 | 10.4% | $0.12 (+0.18%) | $0.5300/acción (2026-12-01) | $0.00 | $0.00 |
| XOM | Energy | 0.395 | $177.30 | $150.19 | $59.30 | 8.8% | $-10.70 (-15.29%) | $1.0700/acción (2026-11-16) | $0.00 | $0.00 |
| CVX | Energy | 0.311 | $224.78 | $197.24 | $61.42 | 9.1% | $-8.58 (-12.25%) | $1.7800/acción (2026-11-18) | $0.00 | $0.00 |
| JPM | Financials | 0.209 | $335.73 | $301.24 | $62.81 | 9.3% | $-7.19 (-10.27%) | $1.6500/acción (2026-10-06) | $0.00 | $0.00 |
| MSFT | Information Technology | 0.131 | $532.73 | $441.28 | $57.98 | 8.6% | $-12.02 (-17.17%) | $0.9800/acción (2026-11-19) | $0.00 | $0.00 |
| V | Financials | 0.172 | $406.96 | $423.24 | $72.80 | 10.8% | $2.80 (+4.00%) | $0.7800/acción (2026-11-10) | $0.00 | $0.00 |
| LMT | Industrials | 0.127 | $549.38 | $581.97 | $74.15 | 11.0% | $4.15 (+5.93%) | $3.6000/acción (2026-12-01) | $0.00 | $0.00 |
| TXN | Information Technology | 0.249 | $279.65 | $286.95 | $71.47 | 10.6% | $1.82 (+2.61%) | $1.5200/acción (2026-10-30) | $0.00 | $0.00 |

**Dividendos acumulados desde el inicio: $0.00**

## 🛰️ Satellite — técnico, corto/mediano plazo (30% del capital)

El motor multi-factor sobre el S&P 500 completo (SMA, momentum, RSI). ⚠️ Esta porción **no tiene edge validado fuera de muestra** — ver `GRADUATION_CRITERIA.md`. Es la parte de aprendizaje/experimentación, con riesgo acotado al 30% del capital.

| Ticker | Sector | Shares | Costo prom. | Precio actual | Valor total | % del sleeve | P&L no realizado |
|---|---|---|---|---|---|---|---|
| TMO | Health Care | 0.114 | $690.08 | $711.33 | $81.42 | 29.8% | $2.43 (+3.08%) |
| CRL | Health Care | 0.062 | $339.66 | $340.55 | $21.16 | 7.8% | $0.06 (+0.26%) |
| MAR | Consumer Discretionary | 0.027 | $396.80 | $398.21 | $10.61 | 3.9% | $0.04 (+0.36%) |
| J | Industrials | 0.327 | $154.68 | $144.24 | $47.14 | 17.3% | $-3.41 (-6.75%) |
| ALL | Financials | 0.038 | $268.70 | $252.87 | $9.54 | 3.5% | $-0.60 (-5.89%) |
| CVNA | Consumer Discretionary | 0.566 | $76.03 | $77.76 | $44.04 | 16.1% | $0.98 (+2.28%) |
| NCLH | Consumer Discretionary | 1.385 | $18.98 | $18.01 | $24.96 | 9.1% | $-1.34 (-5.08%) |
| APP | Communication Services | 0.023 | $439.25 | $448.31 | $10.38 | 3.8% | $0.21 (+2.06%) |
| HAS | Consumer Discretionary | 0.085 | $119.69 | $115.07 | $9.77 | 3.6% | $-0.39 (-3.86%) |

### Concentración y correlación (informativo)

- Posiciones: 9 · N efectivo por peso (1/HHI): **5.47**
- Correlación promedio entre posiciones (retornos diarios, últimas 60 ruedas): **0.21** → N efectivo ajustado por correlación: **2.82**
- Por sector: Health Care 40% · Consumer Discretionary 35% · Industrials 18% · Communication Services 4% · Financials 4%

_Solo mide el riesgo; no cambia decisiones. Un tope sectorial y otras formas de diversificar ya se probaron y empeoraron el resultado fuera de muestra (ver `GRADUATION_CRITERIA.md`)._

### Movimientos ejecutados hoy

_No se ejecutaron movimientos hoy._

### Señales destacadas (top 15 + posiciones abiertas, de 503 tickers evaluados)

| Ticker | Sector | Score | Señal | Precio | Motivo principal |
|---|---|---|---|---|---|
| APP | Communication Services | 71 | BUY | $448.31 | Tendencia de corto plazo alcista: SMA20 (410.76) por encima de SMA50 (348.71). |
| CHTR | Communication Services | 70 | BUY | $173.52 | Tendencia de corto plazo alcista: SMA20 (157.11) por encima de SMA50 (132.84). |
| CVNA | Consumer Discretionary | 68 | BUY | $77.76 | Tendencia de corto plazo alcista: SMA20 (72.68) por encima de SMA50 (68.61). |
| AKAM | Information Technology | 64 | BUY | $112.54 | Tendencia de corto plazo alcista: SMA20 (101.15) por encima de SMA50 (94.95). |
| CPRT | Industrials | 64 | BUY | $32.78 | Tendencia de corto plazo alcista: SMA20 (31.21) por encima de SMA50 (30.34). |
| CMCSA | Communication Services | 59 | BUY | $25.34 | Tendencia de corto plazo alcista: SMA20 (25.62) por encima de SMA50 (24.11). |
| EW | Health Care | 53 | BUY | $106.64 | Tendencia de corto plazo alcista: SMA20 (105.57) por encima de SMA50 (99.05). |
| TKO | Communication Services | 53 | BUY | $216.30 | Tendencia de corto plazo alcista: SMA20 (202.91) por encima de SMA50 (190.61). |
| DPZ | Consumer Discretionary | 52 | BUY | $359.74 | Tendencia de corto plazo alcista: SMA20 (357.28) por encima de SMA50 (334.60). |
| IDXX | Health Care | 51 | BUY | $704.71 | Tendencia de corto plazo alcista: SMA20 (706.60) por encima de SMA50 (648.92). |
| REGN | Health Care | 51 | BUY | $1022.30 | Tendencia de corto plazo alcista: SMA20 (1001.34) por encima de SMA50 (916.03). |
| DLTR | Consumer Staples | 49 | BUY | $147.59 | Tendencia de corto plazo alcista: SMA20 (146.62) por encima de SMA50 (137.11). |
| MCD | Consumer Discretionary | 49 | BUY | $279.15 | Tendencia de corto plazo alcista: SMA20 (279.75) por encima de SMA50 (265.67). |
| TSN | Consumer Staples | 49 | BUY | $62.15 | Tendencia de corto plazo alcista: SMA20 (63.00) por encima de SMA50 (59.32). |
| ZBH | Health Care | 49 | BUY | $103.16 | Tendencia de corto plazo alcista: SMA20 (106.31) por encima de SMA50 (101.79). |
| ALL | Financials | 26 | HOLD | $252.87 | Tendencia de corto plazo alcista: SMA20 (261.82) por encima de SMA50 (256.55). |
| HAS | Consumer Discretionary | 22 | HOLD | $115.07 | Tendencia de corto plazo alcista: SMA20 (114.36) por encima de SMA50 (113.01). |
| MAR | Consumer Discretionary | 22 | HOLD | $398.21 | Tendencia de corto plazo alcista: SMA20 (416.85) por encima de SMA50 (407.51). |
| NCLH | Consumer Discretionary | 22 | HOLD | $18.01 | Tendencia de corto plazo alcista: SMA20 (17.99) por encima de SMA50 (17.23). |
| TMO | Health Care | 13 | HOLD | $711.33 | Tendencia de corto plazo alcista: SMA20 (689.01) por encima de SMA50 (688.94). |
| CRL | Health Care | 2 | HOLD | $340.55 | Tendencia de corto plazo alcista: SMA20 (338.33) por encima de SMA50 (334.71). |
| J | Industrials | -6 | HOLD | $144.24 | Tendencia de corto plazo alcista: SMA20 (149.61) por encima de SMA50 (149.43). |
| SNDK | Information Technology | -68 | SELL | $96.57 | Tendencia de corto plazo bajista: SMA20 (88.88) por debajo de SMA50 (123.37). |
| TWLO | Information Technology | -68 | SELL | $178.29 | Tendencia de corto plazo bajista: SMA20 (181.11) por debajo de SMA50 (214.97). |
| CVS | Health Care | -69 | SELL | $77.64 | Tendencia de corto plazo bajista: SMA20 (81.45) por debajo de SMA50 (85.88). |
| STLD | Materials | -69 | SELL | $204.99 | Tendencia de corto plazo bajista: SMA20 (217.04) por debajo de SMA50 (230.03). |
| EXPE | Consumer Discretionary | -70 | SELL | $230.99 | Tendencia de corto plazo bajista: SMA20 (245.23) por debajo de SMA50 (263.36). |
| LRCX | Information Technology | -70 | SELL | $198.02 | Tendencia de corto plazo bajista: SMA20 (191.98) por debajo de SMA50 (224.53). |
| MCHP | Information Technology | -70 | SELL | $62.72 | Tendencia de corto plazo bajista: SMA20 (59.92) por debajo de SMA50 (66.15). |
| NVDA | Information Technology | -70 | SELL | $138.26 | Tendencia de corto plazo bajista: SMA20 (139.56) por debajo de SMA50 (175.70). |
| TT | Industrials | -71 | SELL | $390.08 | Tendencia de corto plazo bajista: SMA20 (405.14) por debajo de SMA50 (424.51). |
| ETN | Industrials | -72 | SELL | $331.52 | Tendencia de corto plazo bajista: SMA20 (328.93) por debajo de SMA50 (357.13). |
| GLW | Information Technology | -73 | SELL | $111.65 | Tendencia de corto plazo bajista: SMA20 (106.65) por debajo de SMA50 (118.19). |
| INTC | Information Technology | -74 | SELL | $58.11 | Tendencia de corto plazo bajista: SMA20 (56.43) por debajo de SMA50 (69.36). |
| VRT | Industrials | -74 | SELL | $191.65 | Tendencia de corto plazo bajista: SMA20 (182.33) por debajo de SMA50 (200.07). |
| DELL | Information Technology | -75 | SELL | $350.41 | Tendencia de corto plazo bajista: SMA20 (326.78) por debajo de SMA50 (389.86). |
| BE | Industrials | -78 | SELL | $213.06 | Tendencia de corto plazo bajista: SMA20 (186.64) por debajo de SMA50 (202.78). |

#### Detalle de razonamiento (señales destacadas)

**APP** (score 71, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (410.76) por encima de SMA50 (348.71).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 11.8%.
  - RSI 65: zona neutral.
**CHTR** (score 70, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (157.11) por encima de SMA50 (132.84).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 14.9%.
  - RSI 67: zona neutral.
**CVNA** (score 68, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (72.68) por encima de SMA50 (68.61).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 9.5%.
  - RSI 68: zona neutral.
**AKAM** (score 64, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (101.15) por encima de SMA50 (94.95).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 10.9%.
  - RSI 77: sobrecompra, riesgo de corrección.
**CPRT** (score 64, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (31.21) por encima de SMA50 (30.34).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 18.0%.
  - RSI 48: zona neutral.
**CMCSA** (score 59, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (25.62) por encima de SMA50 (24.11).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 1.7%.
  - RSI 44: zona neutral.
**EW** (score 53, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (105.57) por encima de SMA50 (99.05).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 1.6%.
  - RSI 53: zona neutral.
**TKO** (score 53, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (202.91) por encima de SMA50 (190.61).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 6.4%.
  - RSI 77: sobrecompra, riesgo de corrección.
**DPZ** (score 52, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (357.28) por encima de SMA50 (334.60).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 1.5%.
  - RSI 54: zona neutral.
**IDXX** (score 51, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (706.60) por encima de SMA50 (648.92).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -1.0%.
  - RSI 43: zona neutral.
**REGN** (score 51, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (1001.34) por encima de SMA50 (916.03).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 2.1%.
  - RSI 58: zona neutral.
**DLTR** (score 49, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (146.62) por encima de SMA50 (137.11).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -0.5%.
  - RSI 49: zona neutral.
**MCD** (score 49, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (279.75) por encima de SMA50 (265.67).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -0.7%.
  - RSI 48: zona neutral.
**TSN** (score 49, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (63.00) por encima de SMA50 (59.32).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -0.8%.
  - RSI 47: zona neutral.
**ZBH** (score 49, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (106.31) por encima de SMA50 (101.79).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -2.8%.
  - RSI 31: zona neutral.
**ALL** (score 26, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (261.82) por encima de SMA50 (256.55).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -3.8%.
  - RSI 33: zona neutral.
**HAS** (score 22, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (114.36) por encima de SMA50 (113.01).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 2.9%.
  - RSI 61: zona neutral.
**MAR** (score 22, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (416.85) por encima de SMA50 (407.51).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -6.1%.
  - RSI 31: zona neutral.
**NCLH** (score 22, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (17.99) por encima de SMA50 (17.23).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -5.9%.
  - RSI 58: zona neutral.
**TMO** (score 13, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (689.01) por encima de SMA50 (688.94).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 2.5%.
  - RSI 58: zona neutral.
**CRL** (score 2, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (338.33) por encima de SMA50 (334.71).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -5.3%.
  - RSI 52: zona neutral.
**J** (score -6, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (149.61) por encima de SMA50 (149.43).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -6.4%.
  - RSI 47: zona neutral.
**SNDK** (score -68, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (88.88) por debajo de SMA50 (123.37).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -4.5%.
  - RSI 58: zona neutral.
**TWLO** (score -68, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (181.11) por debajo de SMA50 (214.97).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -7.3%.
  - RSI 44: zona neutral.
**CVS** (score -69, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (81.45) por debajo de SMA50 (85.88).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -9.0%.
  - RSI 36: zona neutral.
**STLD** (score -69, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (217.04) por debajo de SMA50 (230.03).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -8.9%.
  - RSI 38: zona neutral.
**EXPE** (score -70, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (245.23) por debajo de SMA50 (263.36).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -8.7%.
  - RSI 40: zona neutral.
**LRCX** (score -70, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (191.98) por debajo de SMA50 (224.53).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -6.1%.
  - RSI 52: zona neutral.
**MCHP** (score -70, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (59.92) por debajo de SMA50 (66.15).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -6.2%.
  - RSI 53: zona neutral.
**NVDA** (score -70, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (139.56) por debajo de SMA50 (175.70).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -8.2%.
  - RSI 42: zona neutral.
**TT** (score -71, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (405.14) por debajo de SMA50 (424.51).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -9.8%.
  - RSI 42: zona neutral.
**ETN** (score -72, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (328.93) por debajo de SMA50 (357.13).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -6.9%.
  - RSI 52: zona neutral.
**GLW** (score -73, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (106.65) por debajo de SMA50 (118.19).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -6.7%.
  - RSI 56: zona neutral.
**INTC** (score -74, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (56.43) por debajo de SMA50 (69.36).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -7.8%.
  - RSI 51: zona neutral.
**VRT** (score -74, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (182.33) por debajo de SMA50 (200.07).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -6.8%.
  - RSI 56: zona neutral.
**DELL** (score -75, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (326.78) por debajo de SMA50 (389.86).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -6.8%.
  - RSI 57: zona neutral.
**BE** (score -78, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (186.64) por debajo de SMA50 (202.78).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -6.2%.
  - RSI 65: zona neutral.

---
_Generado automáticamente el 2026-12-17T20:02:00.680Z. Fuente de datos: Yahoo Finance (público, retrasado). No constituye asesoría financiera._
## Análisis cualitativo de cierre (agente con búsqueda web)

El mercado de EEUU tuvo una jornada fuertemente alcista el 17-dic, liderada por tecnología y chips (Nvidia, Micron antes de resultados): las fuentes reportan intradía S&P 500 ~+2,2% y Nasdaq ~+3%, aunque no pude confirmar el cierre oficial y las cifras difieren entre fuentes. Esto sigue a un rebote previo tras dato de inflación mayorista (PPI) alto.

### Core (largo plazo)

- **JNJ**: caída reciente por guía de EPS 2027 bajo el consenso y un Phase 3 fallido de milvexian (ACV); Morgan Stanley subió objetivo a $310 y Guggenheim a $295. Refuerza el gatillo de venta ya señalado (payout ratio/dividendo) como punto a vigilar, pero el consenso analista sigue positivo; resultados Q4 el 26-ene.
- **MSFT**: acumula más de -24% desde noviembre por dudas sobre OpenAI; JPMorgan mantiene Overweight (objetivo $625) y Morgan Stanley la nombra top pick de software 2027. Refuerza el caso alcista de research-notes (consenso strong_buy), aunque confirma el riesgo de concentración en OpenAI.
- **XOM / CVX**: subieron ~2% intradía tras semanas de caída por el petróleo en mínimos de 4 meses (WTI ~$76); hay debate sobre que siguen valuadas como si el crudo estuviera >$100. Matiza el caso alcista de ambas (riesgo de precio del crudo); CVX avanza en proyecto de gran yacimiento.

### Satellite (técnico)

- **APP**: cerró ~$448 (+3,6% según una fuente) con oferta de $1.5B por Criteo y cobertura iniciada por Mizuho (Outperform, $550); hay un informe de un vendedor en corto que cuestiona el crecimiento. Refuerza el score técnico y el caso alcista, con riesgo reputacional abierto.
- **CVNA**: un artículo reporta caída de ~4% por margen y EPS Q3 (fecha incierta, puede no ser de hoy); contradice parcialmente la señal técnica alcista.

### Fuentes

- [Stock Market Today: Nasdaq, S&P 500 Soar as Nvidia Paces AI Rally](https://finance.yahoo.com/markets/stocks/articles/stock-market-today-nasdaq-p-132355126.html)
- [Stock Market Today: Nasdaq Jumps 2.97%, S&P 500 Gains 2.23%](https://aroundprague.cz/en/news/us/stock-market-today-nasdaq-jumps-2-97-s-p-500-gains-2-23-as-nvidia-leads-chip)
- [Johnson & Johnson (JNJ) Stock Price & News - Robinhood](https://robinhood.com/us/en/stocks/JNJ/)
- [Morgan Stanley Issues Positive Forecast for JNJ - Defense World](https://www.defenseworld.net/2026/12/16/morgan-stanley-issues-positive-forecast-for-johnson-johnson-nysejnj-stock-price.html)
- [Forget OpenAI's IPO Date: Microsoft Catalyst - MarketBeat](https://marketbeat.com/articles/forget-openais-ipo-date-microsoft-investors-have-a-bigger-catalyst-to-watch/?amp=)
- [Microsoft Stock Rises - Benzinga](https://www.benzinga.com/trading-ideas/movers/26/12/64165282/microsoft-stock-rises-whats-happening)
- [Oil Fell 21%, Exxon Stock 9% - Trefis](https://www.trefis.com/stock/xom/articles/631573/oil-fell-21-exxon-stock-9-what-s-priced-in/2026-12-07)
- [Chevron Moves to Tap One of the World's Biggest Oilfields - Benzinga](https://benzinga.com/markets/large-cap/26/12/64238536/chevron-moves-to-tap-one-of-the-worlds-biggest-oilfields)
- [AppLovin Is Buying Into Ad Tech With a $1.5 Billion Offer for Criteo](https://finance.yahoo.com/media-advertising/articles/applovin-buying-ad-tech-1-171342801.html)
- [Carvana's 4% Slide Is Overblown](https://api.finexus.net/api/news/earnings/139007/html)

⚠️ Este análisis cualitativo es generado por un agente con búsqueda web, no está validado por backtest, y sigue siendo parte de una simulación 100% educativa — no es asesoría financiera real.
