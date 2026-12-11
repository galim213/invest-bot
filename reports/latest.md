# Reporte diario de inversión (simulado) — 2026-12-11

> ⚠️ **Simulación educativa con dinero ficticio.** No es asesoría financiera real ni una recomendación de inversión. No constituye asesoría financiera.

## Resumen combinado (core + satellite)

- Capital inicial total: $1000.00
- Valor total hoy: **$953.76**
- P&L acumulado: $-46.24 (-4.62%)
- Core (70%, largo plazo): $682.40 (-2.51%) | Satellite (30%, técnico): $271.36 (-9.55%)

**Régimen de mercado: BAJISTA** (benchmark vs su SMA200) — _solo informativo, no bloquea trades del satellite: lo probamos como filtro y empeoró el resultado fuera de muestra (ver validación multi-régimen)._

## Panorama de riesgo macro (contexto, no predicción)

- **VIX**: 23.18 — ELEVADO (Por encima del promedio histórico (~15-20).) Variación 10d: +1.2 pts.
- **Curva de rendimientos (10 años vs 3 meses)**: +0.64 pts — normal (sin inversión).
- **Spread de crédito (proxy HYG vs LQD, 20d)**: -2.00 pts — **ESTRÉS**.
- **Índice dólar (DXY)**: 105.52 (variación 10d: +1.13)

## 🏛️ Core — largo plazo, dividendos (70% del capital)

Comprado una sola vez, en partes iguales, en empresas de calidad con dividendo real. No se tradea con señales técnicas diarias — la lógica acá es "ser dueño y aguantar", no "adivinar el próximo movimiento".

| Ticker | Sector | Shares | Costo prom. | Precio actual | Valor total | % del sleeve | P&L no realizado | Último dividendo (de la empresa) | Cobrado este año | Cobrado desde el inicio |
|---|---|---|---|---|---|---|---|---|---|---|
| JNJ | Health Care | 0.270 | $259.61 | $259.90 | $70.08 | 10.3% | $0.08 (+0.11%) | $1.3400/acción (2026-11-24) | $0.00 | $0.00 |
| PG | Consumer Staples | 0.442 | $158.20 | $173.62 | $76.82 | 11.3% | $6.82 (+9.75%) | $1.0890/acción (2026-10-23) | $0.00 | $0.00 |
| KO | Consumer Staples | 0.755 | $92.72 | $94.59 | $71.41 | 10.5% | $1.41 (+2.01%) | $0.5300/acción (2026-12-01) | $0.00 | $0.00 |
| XOM | Energy | 0.395 | $177.30 | $152.94 | $60.38 | 8.8% | $-9.62 (-13.74%) | $1.0700/acción (2026-11-16) | $0.00 | $0.00 |
| CVX | Energy | 0.311 | $224.78 | $199.18 | $62.03 | 9.1% | $-7.97 (-11.39%) | $1.7800/acción (2026-11-18) | $0.00 | $0.00 |
| JPM | Financials | 0.209 | $335.73 | $302.71 | $63.12 | 9.2% | $-6.88 (-9.83%) | $1.6500/acción (2026-10-06) | $0.00 | $0.00 |
| MSFT | Information Technology | 0.131 | $532.73 | $441.02 | $57.95 | 8.5% | $-12.05 (-17.22%) | $0.9800/acción (2026-11-19) | $0.00 | $0.00 |
| V | Financials | 0.172 | $406.96 | $429.64 | $73.90 | 10.8% | $3.90 (+5.57%) | $0.7800/acción (2026-11-10) | $0.00 | $0.00 |
| LMT | Industrials | 0.127 | $549.38 | $609.71 | $77.69 | 11.4% | $7.69 (+10.98%) | $3.6000/acción (2026-12-01) | $0.00 | $0.00 |
| TXN | Information Technology | 0.249 | $279.65 | $277.15 | $69.03 | 10.1% | $-0.62 (-0.89%) | $1.5200/acción (2026-10-30) | $0.00 | $0.00 |

**Dividendos acumulados desde el inicio: $0.00**

## 🛰️ Satellite — técnico, corto/mediano plazo (30% del capital)

El motor multi-factor sobre el S&P 500 completo (SMA, momentum, RSI). ⚠️ Esta porción **no tiene edge validado fuera de muestra** — ver `GRADUATION_CRITERIA.md`. Es la parte de aprendizaje/experimentación, con riesgo acotado al 30% del capital.

| Ticker | Sector | Shares | Costo prom. | Precio actual | Valor total | % del sleeve | P&L no realizado |
|---|---|---|---|---|---|---|---|
| TMO | Health Care | 0.114 | $690.08 | $668.11 | $76.47 | 28.2% | $-2.51 (-3.18%) |
| CRL | Health Care | 0.062 | $339.66 | $326.43 | $20.28 | 7.5% | $-0.82 (-3.89%) |
| MAR | Consumer Discretionary | 0.027 | $396.80 | $419.82 | $11.18 | 4.1% | $0.61 (+5.80%) |
| J | Industrials | 0.327 | $154.68 | $150.06 | $49.04 | 18.1% | $-1.51 (-2.99%) |
| ALL | Financials | 0.038 | $268.70 | $253.03 | $9.55 | 3.5% | $-0.59 (-5.83%) |
| CVNA | Consumer Discretionary | 0.566 | $76.03 | $78.07 | $44.21 | 16.3% | $1.16 (+2.69%) |
| NCLH | Consumer Discretionary | 1.385 | $18.98 | $19.10 | $26.47 | 9.8% | $0.17 (+0.66%) |
| APP | Communication Services | 0.023 | $439.25 | $445.01 | $10.30 | 3.8% | $0.13 (+1.31%) |
| HAS | Consumer Discretionary | 0.085 | $119.69 | $119.03 | $10.11 | 3.7% | $-0.06 (-0.56%) |

### Concentración y correlación (informativo)

- Posiciones: 9 · N efectivo por peso (1/HHI): **5.65**
- Correlación promedio entre posiciones (retornos diarios, últimas 60 ruedas): **0.20** → N efectivo ajustado por correlación: **2.90**
- Por sector: Health Care 38% · Consumer Discretionary 36% · Industrials 19% · Communication Services 4% · Financials 4%

_Solo mide el riesgo; no cambia decisiones. Un tope sectorial y otras formas de diversificar ya se probaron y empeoraron el resultado fuera de muestra (ver `GRADUATION_CRITERIA.md`)._

### Movimientos ejecutados hoy

_No se ejecutaron movimientos hoy._

### Señales destacadas (top 15 + posiciones abiertas, de 503 tickers evaluados)

| Ticker | Sector | Score | Señal | Precio | Motivo principal |
|---|---|---|---|---|---|
| BIIB | Health Care | 66 | BUY | $302.80 | Tendencia de corto plazo alcista: SMA20 (272.14) por encima de SMA50 (253.31). |
| CVNA | Consumer Discretionary | 65 | BUY | $78.07 | Tendencia de corto plazo alcista: SMA20 (71.53) por encima de SMA50 (67.51). |
| NCLH | Consumer Discretionary | 65 | BUY | $19.10 | Tendencia de corto plazo alcista: SMA20 (17.97) por encima de SMA50 (17.01). |
| APP | Communication Services | 64 | BUY | $445.01 | Tendencia de corto plazo alcista: SMA20 (403.24) por encima de SMA50 (335.63). |
| CBOE | Financials | 63 | BUY | $372.02 | Tendencia de corto plazo alcista: SMA20 (367.18) por encima de SMA50 (339.58). |
| CHTR | Communication Services | 63 | BUY | $176.39 | Tendencia de corto plazo alcista: SMA20 (150.20) por encima de SMA50 (127.62). |
| CMG | Consumer Discretionary | 59 | BUY | $40.27 | Tendencia de corto plazo alcista: SMA20 (37.59) por encima de SMA50 (33.98). |
| TKO | Communication Services | 59 | HOLD | $212.16 | Tendencia de corto plazo alcista: SMA20 (197.73) por encima de SMA50 (187.82). |
| HAS | Consumer Discretionary | 58 | BUY | $119.03 | Tendencia de corto plazo alcista: SMA20 (114.85) por encima de SMA50 (110.91). |
| TSN | Consumer Staples | 56 | BUY | $62.78 | Tendencia de corto plazo alcista: SMA20 (62.86) por encima de SMA50 (58.40). |
| PANW | Information Technology | 55 | BUY | $441.03 | Tendencia de corto plazo alcista: SMA20 (390.94) por encima de SMA50 (377.11). |
| STZ | Consumer Staples | 53 | BUY | $143.79 | Tendencia de corto plazo alcista: SMA20 (143.11) por encima de SMA50 (136.32). |
| VRSK | Industrials | 53 | BUY | $212.04 | Tendencia de corto plazo alcista: SMA20 (204.89) por encima de SMA50 (195.73). |
| GEN | Information Technology | 52 | BUY | $31.61 | Tendencia de corto plazo alcista: SMA20 (30.83) por encima de SMA50 (27.84). |
| LH | Health Care | 50 | BUY | $379.64 | Tendencia de corto plazo alcista: SMA20 (374.75) por encima de SMA50 (352.04). |
| J | Industrials | 37 | BUY | $150.06 | Tendencia de corto plazo alcista: SMA20 (152.39) por encima de SMA50 (148.92). |
| MAR | Consumer Discretionary | 36 | BUY | $419.82 | Tendencia de corto plazo alcista: SMA20 (421.60) por encima de SMA50 (404.13). |
| ALL | Financials | 33 | HOLD | $253.03 | Tendencia de corto plazo alcista: SMA20 (265.75) por encima de SMA50 (254.57). |
| CRL | Health Care | 13 | HOLD | $326.43 | Tendencia de corto plazo alcista: SMA20 (339.16) por encima de SMA50 (332.39). |
| TMO | Health Care | 7 | HOLD | $668.11 | Tendencia de corto plazo alcista: SMA20 (690.57) por encima de SMA50 (687.43). |
| DELL | Information Technology | -69 | SELL | $299.24 | Tendencia de corto plazo bajista: SMA20 (328.25) por debajo de SMA50 (409.72). |
| STLD | Materials | -69 | SELL | $209.01 | Tendencia de corto plazo bajista: SMA20 (220.86) por debajo de SMA50 (232.42). |
| CAT | Industrials | -70 | SELL | $530.63 | Tendencia de corto plazo bajista: SMA20 (561.75) por debajo de SMA50 (645.27). |
| FIS | Financials | -70 | SELL | $23.12 | Tendencia de corto plazo bajista: SMA20 (26.47) por debajo de SMA50 (31.20). |
| MSFT | Information Technology | -70 | SELL | $441.02 | Tendencia de corto plazo bajista: SMA20 (481.95) por debajo de SMA50 (510.37). |
| QCOM | Information Technology | -72 | SELL | $155.63 | Tendencia de corto plazo bajista: SMA20 (163.30) por debajo de SMA50 (169.60). |
| CRM | Information Technology | -72 | SELL | $164.57 | Tendencia de corto plazo bajista: SMA20 (188.58) por debajo de SMA50 (214.59). |
| TRMB | Information Technology | -72 | SELL | $52.76 | Tendencia de corto plazo bajista: SMA20 (54.22) por debajo de SMA50 (57.78). |
| CIEN | Information Technology | -74 | SELL | $235.99 | Tendencia de corto plazo bajista: SMA20 (263.65) por debajo de SMA50 (310.95). |
| COIN | Financials | -74 | SELL | $97.89 | Tendencia de corto plazo bajista: SMA20 (105.96) por debajo de SMA50 (139.53). |
| ADBE | Information Technology | -75 | SELL | $206.40 | Tendencia de corto plazo bajista: SMA20 (223.83) por debajo de SMA50 (236.99). |
| ORCL | Information Technology | -76 | SELL | $97.07 | Tendencia de corto plazo bajista: SMA20 (106.83) por debajo de SMA50 (121.29). |
| SMCI | Information Technology | -77 | SELL | $21.65 | Tendencia de corto plazo bajista: SMA20 (23.94) por debajo de SMA50 (30.38). |
| TWLO | Information Technology | -77 | SELL | $165.55 | Tendencia de corto plazo bajista: SMA20 (185.98) por debajo de SMA50 (223.88). |
| NVDA | Information Technology | -81 | SELL | $128.43 | Tendencia de corto plazo bajista: SMA20 (145.60) por debajo de SMA50 (184.59). |

#### Detalle de razonamiento (señales destacadas)

**BIIB** (score 66, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (272.14) por encima de SMA50 (253.31).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 14.6%.
  - RSI 73: sobrecompra, riesgo de corrección.
**CVNA** (score 65, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (71.53) por encima de SMA50 (67.51).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 11.4%.
  - RSI 75: sobrecompra, riesgo de corrección.
**NCLH** (score 65, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (17.97) por encima de SMA50 (17.01).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 12.6%.
  - RSI 76: sobrecompra, riesgo de corrección.
**APP** (score 64, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (403.24) por encima de SMA50 (335.63).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 11.5%.
  - RSI 77: sobrecompra, riesgo de corrección.
**CBOE** (score 63, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (367.18) por encima de SMA50 (339.58).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 6.2%.
  - RSI 60: zona neutral.
**CHTR** (score 63, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (150.20) por encima de SMA50 (127.62).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 14.6%.
  - RSI 79: sobrecompra, riesgo de corrección.
**CMG** (score 59, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (37.59) por encima de SMA50 (33.98).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 7.9%.
  - RSI 75: sobrecompra, riesgo de corrección.
**TKO** (score 59, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (197.73) por encima de SMA50 (187.82).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 9.5%.
  - RSI 89: sobrecompra, riesgo de corrección.
  - Compra bloqueada por sobrecompra extrema (RSI 89 >= 80): se espera una corrección antes de entrar.
**HAS** (score 58, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (114.85) por encima de SMA50 (110.91).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 9.1%.
  - RSI 63: zona neutral.
**TSN** (score 56, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (62.86) por encima de SMA50 (58.40).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 0.2%.
  - RSI 40: zona neutral.
**PANW** (score 55, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (390.94) por encima de SMA50 (377.11).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 20.3%.
  - RSI 75: sobrecompra, riesgo de corrección.
**STZ** (score 53, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (143.11) por encima de SMA50 (136.32).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 2.0%.
  - RSI 54: zona neutral.
**VRSK** (score 53, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (204.89) por encima de SMA50 (195.73).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 4.1%.
  - RSI 62: zona neutral.
**GEN** (score 52, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (30.83) por encima de SMA50 (27.84).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 3.7%.
  - RSI 66: zona neutral.
**LH** (score 50, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (374.75) por encima de SMA50 (352.04).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 2.5%.
  - RSI 62: zona neutral.
**J** (score 37, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (152.39) por encima de SMA50 (148.92).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 2.6%.
  - RSI 50: zona neutral.
**MAR** (score 36, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (421.60) por encima de SMA50 (404.13).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -0.3%.
  - RSI 64: zona neutral.
**ALL** (score 33, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (265.75) por encima de SMA50 (254.57).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -6.8%.
  - RSI 36: zona neutral.
**CRL** (score 13, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (339.16) por encima de SMA50 (332.39).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -3.2%.
  - RSI 56: zona neutral.
**TMO** (score 7, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (690.57) por encima de SMA50 (687.43).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -2.2%.
  - RSI 50: zona neutral.
**DELL** (score -69, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (328.25) por debajo de SMA50 (409.72).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -5.6%.
  - RSI 54: zona neutral.
**STLD** (score -69, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (220.86) por debajo de SMA50 (232.42).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -5.9%.
  - RSI 52: zona neutral.
**CAT** (score -70, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (561.75) por debajo de SMA50 (645.27).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -5.5%.
  - RSI 55: zona neutral.
**FIS** (score -70, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (26.47) por debajo de SMA50 (31.20).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -18.0%.
  - RSI 34: zona neutral.
**MSFT** (score -70, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (481.95) por debajo de SMA50 (510.37).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -10.5%.
  - RSI 33: zona neutral.
**QCOM** (score -72, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (163.30) por debajo de SMA50 (169.60).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -12.7%.
  - RSI 54: zona neutral.
**CRM** (score -72, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (188.58) por debajo de SMA50 (214.59).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -17.0%.
  - RSI 36: zona neutral.
**TRMB** (score -72, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (54.22) por debajo de SMA50 (57.78).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -5.4%.
  - RSI 60: zona neutral.
**CIEN** (score -74, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (263.65) por debajo de SMA50 (310.95).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -8.0%.
  - RSI 50: zona neutral.
**COIN** (score -74, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (105.96) por debajo de SMA50 (139.53).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -8.5%.
  - RSI 47: zona neutral.
**ADBE** (score -75, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (223.83) por debajo de SMA50 (236.99).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -12.1%.
  - RSI 41: zona neutral.
**ORCL** (score -76, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (106.83) por debajo de SMA50 (121.29).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -9.4%.
  - RSI 46: zona neutral.
**SMCI** (score -77, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (23.94) por debajo de SMA50 (30.38).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -8.9%.
  - RSI 50: zona neutral.
**TWLO** (score -77, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (185.98) por debajo de SMA50 (223.88).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -10.8%.
  - RSI 45: zona neutral.
**NVDA** (score -81, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (145.60) por debajo de SMA50 (184.59).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -14.5%.
  - RSI 52: zona neutral.

---
_Generado automáticamente el 2026-12-11T20:06:48.578Z. Fuente de datos: Yahoo Finance (público, retrasado). No constituye asesoría financiera._
## Análisis cualitativo de cierre (agente con búsqueda web)

Las fuentes encontradas solo trajeron cifras intradía del 11-dic (S&P 500 +0,6% y Nasdaq +1,2% a media rueda); el cierre oficial no estaba disponible. El día anterior (10-dic) hubo una caída fuerte (S&P 500 -2,91%, Nasdaq -3,03%) por temores de financiamiento de infraestructura de IA, inflación persistente y señales hawkish de la Fed. El petróleo cayó ~5% el 11-dic a mínimos desde agosto, lo que pesó sobre las energéticas.

### Core (largo plazo)

- **XOM / CVX**: bajaron ~4,5% en la mañana del 11-dic con el petróleo (Brent ~$85,6, WTI ~$77,6, mínimos desde agosto), por una resolución de la Cámara de EEUU para terminar la participación militar contra Irán (menos prima geopolítica) y proyecciones de la IEA de oferta por encima de la demanda hasta 2027. Esto explica sus pérdidas no realizadas (-13,7% y -11,4%); el caso alcista de research-notes (P/E futuro bajo, resultados 3/4 y 4/4 sobre expectativas) no se contradice, pero el riesgo es cíclico/de commodity.
- **MSFT**: acumula ~-14% en un mes; cayó ~3,3-3,6% el 10-dic (preocupación por gasto de capital en IA, presión regulatoria/EU cloud, rebalanceo de fin de año) y quedó bajo $450. Contradice en lo inmediato el momentum, pero el caso alcista de research-notes (analistas 53→55 compras, P/E futuro 18,2, margen 40%) sigue intacto; la nota de ventas de insiders sigue siendo débil.
- **JNJ**: aprobaciones de la FDA (Tecvayli y Talvey) el 10-dic, aunque la acción cayó ~3,5% ese día; las fuentes mencionan un outlook de ganancias 2027 bajo el consenso y litigios. Es consistente con el sellTrigger vigente en research-notes (payout ratio >100% haría insostenible el dividendo): vigilar.

### Satellite (técnico)

No encontré noticias específicas relevantes para los tickers destacados del satellite (sin trades hoy).

### Fuentes

- [Stock Market News for Dec 11, 2026](https://finance.yahoo.com/markets/stocks/articles/stock-market-news-dec-11-132900064.html)
- [S&P 500 sinks 2.91% as Dow slides 3.13% and Nasdaq falls 3.03%](https://ceoeconomy.com/article/nyse-market-close-2026-12-10)
- [Stock Market Today: Dow, S&P 500, and Nasdaq in Focus Heading Into Noon Trading](https://finance.yahoo.com/markets/stocks/articles/stock-market-today-dow-p-164859238.html)
- [Exxon (XOM) Stock Is Down 4.5% Today: Oil Prices Sink](https://www.gurufocus.com/news/9252666/exxon-xom-stock-is-down-45-today-oil-prices-sink)
- [Why Chevron (CVX) Stock Is Down 4.4% Today: Oil Prices Sink](https://www.gurufocus.com/news/9252669/why-chevron-cvx-stock-is-down-44-today-oil-prices-sink)
- [Microsoft Corp Stock (MSFT) Moved Down by 3.24% on Dec 10](https://www.tradingkey.com/news/market-movers/262344486-market-movers-msft-20261210)
- [MSFT Stock Breaks $450 Support](https://www.fxleaders.com/news/2026/12/10/msft-stock-breaks-450-support-as-microsoft-dividend-yield-trails-treasury-bonds-and-ai-costs-rise/)
- [Johnson & Johnson stock: FDA approves two blood cancer treatments](https://ad-hoc-news.de/boerse/news/corporate-news/johnson-und-johnson-stock-fda-approves-two-blood-cancer-treatments/70665619)
- [Johnson & Johnson (NYSE:JNJ) Stock Price Down 3.5%](https://www.marketbeat.com/instant-alerts/price-johnson-johnson-nyse-jnj-stock-price-down-35-whats-next-2026-12-10/)

⚠️ Este análisis cualitativo es generado por un agente con búsqueda web, no está validado por backtest, y sigue siendo parte de una simulación 100% educativa — no es asesoría financiera real.
