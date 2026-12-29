# Reporte diario de inversión (simulado) — 2026-12-29

> ⚠️ **Simulación educativa con dinero ficticio.** No es asesoría financiera real ni una recomendación de inversión. No constituye asesoría financiera.

## Resumen combinado (core + satellite)

- Capital inicial total: $1000.00
- Valor total hoy: **$982.42**
- P&L acumulado: $-17.58 (-1.76%)
- Core (70%, largo plazo): $705.24 (+0.75%) | Satellite (30%, técnico): $277.18 (-7.61%)

**Régimen de mercado: ALCISTA** (benchmark vs su SMA200) — _solo informativo, no bloquea trades del satellite: lo probamos como filtro y empeoró el resultado fuera de muestra (ver validación multi-régimen)._

## Panorama de riesgo macro (contexto, no predicción)

- **VIX**: 15.64 — CALMA (Dentro del rango histórico normal.) Variación 10d: -9.8 pts.
- **Curva de rendimientos (10 años vs 3 meses)**: +0.74 pts — normal (sin inversión).
- **Spread de crédito (proxy HYG vs LQD, 20d)**: 0.66 pts — normal.
- **Índice dólar (DXY)**: 106.81 (variación 10d: +1.09)

## 🏛️ Core — largo plazo, dividendos (70% del capital)

Comprado una sola vez, en partes iguales, en empresas de calidad con dividendo real. No se tradea con señales técnicas diarias — la lógica acá es "ser dueño y aguantar", no "adivinar el próximo movimiento".

| Ticker | Sector | Shares | Costo prom. | Precio actual | Valor total | % del sleeve | P&L no realizado | Último dividendo (de la empresa) | Cobrado este año | Cobrado desde el inicio |
|---|---|---|---|---|---|---|---|---|---|---|
| JNJ | Health Care | 0.270 | $259.61 | $259.39 | $69.94 | 9.9% | $-0.06 (-0.09%) | $1.3400/acción (2026-11-24) | $0.00 | $0.00 |
| PG | Consumer Staples | 0.442 | $158.20 | $175.09 | $77.47 | 11.0% | $7.47 (+10.68%) | $1.0890/acción (2026-10-23) | $0.00 | $0.00 |
| KO | Consumer Staples | 0.755 | $92.72 | $94.77 | $71.54 | 10.1% | $1.54 (+2.21%) | $0.5300/acción (2026-12-01) | $0.00 | $0.00 |
| XOM | Energy | 0.395 | $177.30 | $163.19 | $64.43 | 9.1% | $-5.57 (-7.96%) | $1.0700/acción (2026-11-16) | $0.00 | $0.00 |
| CVX | Energy | 0.311 | $224.78 | $215.21 | $67.02 | 9.5% | $-2.98 (-4.26%) | $1.7800/acción (2026-11-18) | $0.00 | $0.00 |
| JPM | Financials | 0.209 | $335.73 | $311.30 | $64.91 | 9.2% | $-5.09 (-7.28%) | $1.6500/acción (2026-10-06) | $0.00 | $0.00 |
| MSFT | Information Technology | 0.131 | $532.73 | $461.15 | $60.59 | 8.6% | $-9.41 (-13.44%) | $0.9800/acción (2026-11-19) | $0.00 | $0.00 |
| V | Financials | 0.172 | $406.96 | $446.95 | $76.88 | 10.9% | $6.88 (+9.83%) | $0.7800/acción (2026-11-10) | $0.00 | $0.00 |
| LMT | Industrials | 0.127 | $549.38 | $627.32 | $79.93 | 11.3% | $9.93 (+14.19%) | $3.6000/acción (2026-12-01) | $0.00 | $0.00 |
| TXN | Information Technology | 0.249 | $279.65 | $291.18 | $72.52 | 10.3% | $2.87 (+4.12%) | $1.5200/acción (2026-10-30) | $0.00 | $0.00 |

**Dividendos acumulados desde el inicio: $0.00**

## 🛰️ Satellite — técnico, corto/mediano plazo (30% del capital)

El motor multi-factor sobre el S&P 500 completo (SMA, momentum, RSI). ⚠️ Esta porción **no tiene edge validado fuera de muestra** — ver `GRADUATION_CRITERIA.md`. Es la parte de aprendizaje/experimentación, con riesgo acotado al 30% del capital.

| Ticker | Sector | Shares | Costo prom. | Precio actual | Valor total | % del sleeve | P&L no realizado |
|---|---|---|---|---|---|---|---|
| TMO | Health Care | 0.114 | $690.08 | $728.06 | $83.33 | 30.1% | $4.35 (+5.50%) |
| CRL | Health Care | 0.062 | $339.66 | $360.49 | $22.40 | 8.1% | $1.29 (+6.13%) |
| MAR | Consumer Discretionary | 0.027 | $396.80 | $406.66 | $10.83 | 3.9% | $0.26 (+2.48%) |
| J | Industrials | 0.327 | $154.68 | $145.55 | $47.56 | 17.2% | $-2.98 (-5.90%) |
| ALL | Financials | 0.038 | $268.70 | $265.01 | $10.00 | 3.6% | $-0.14 (-1.38%) |
| CVNA | Consumer Discretionary | 0.566 | $76.03 | $79.21 | $44.86 | 16.2% | $1.80 (+4.19%) |
| NCLH | Consumer Discretionary | 1.385 | $18.98 | $17.39 | $24.09 | 8.7% | $-2.20 (-8.38%) |
| APP | Communication Services | 0.023 | $439.25 | $493.93 | $11.44 | 4.1% | $1.27 (+12.45%) |

### Concentración y correlación (informativo)

- Posiciones: 8 · N efectivo por peso (1/HHI): **5.12**
- Correlación promedio entre posiciones (retornos diarios, últimas 60 ruedas): **0.22** → N efectivo ajustado por correlación: **2.71**
- Por sector: Health Care 42% · Consumer Discretionary 31% · Industrials 19% · Communication Services 4% · Financials 4%

_Solo mide el riesgo; no cambia decisiones. Un tope sectorial y otras formas de diversificar ya se probaron y empeoraron el resultado fuera de muestra (ver `GRADUATION_CRITERIA.md`)._

### Movimientos ejecutados hoy

_No se ejecutaron movimientos hoy._

### Señales destacadas (top 15 + posiciones abiertas, de 503 tickers evaluados)

| Ticker | Sector | Score | Señal | Precio | Motivo principal |
|---|---|---|---|---|---|
| MRNA | Health Care | 79 | BUY | $250.50 | Tendencia de corto plazo alcista: SMA20 (243.12) por encima de SMA50 (232.36). |
| CDW | Information Technology | 77 | BUY | $188.16 | Tendencia de corto plazo alcista: SMA20 (179.83) por encima de SMA50 (170.04). |
| MPWR | Information Technology | 75 | BUY | $1421.44 | Tendencia de corto plazo alcista: SMA20 (1397.05) por encima de SMA50 (1318.66). |
| GNRC | Industrials | 72 | BUY | $239.16 | Tendencia de corto plazo alcista: SMA20 (223.25) por encima de SMA50 (206.73). |
| PWR | Industrials | 72 | BUY | $668.01 | Tendencia de corto plazo alcista: SMA20 (641.14) por encima de SMA50 (610.33). |
| AKAM | Information Technology | 71 | BUY | $121.63 | Tendencia de corto plazo alcista: SMA20 (111.31) por encima de SMA50 (97.96). |
| PANW | Information Technology | 71 | BUY | $506.93 | Tendencia de corto plazo alcista: SMA20 (463.05) por encima de SMA50 (395.65). |
| FFIV | Information Technology | 69 | BUY | $457.30 | Tendencia de corto plazo alcista: SMA20 (414.45) por encima de SMA50 (377.97). |
| GEN | Information Technology | 69 | BUY | $33.17 | Tendencia de corto plazo alcista: SMA20 (31.80) por encima de SMA50 (29.75). |
| FTNT | Information Technology | 68 | BUY | $207.49 | Tendencia de corto plazo alcista: SMA20 (179.83) por encima de SMA50 (157.15). |
| META | Communication Services | 68 | BUY | $721.78 | Tendencia de corto plazo alcista: SMA20 (681.28) por encima de SMA50 (648.62). |
| PLTR | Information Technology | 67 | BUY | $207.28 | Tendencia de corto plazo alcista: SMA20 (190.70) por encima de SMA50 (181.13). |
| IBM | Information Technology | 66 | BUY | $284.31 | Tendencia de corto plazo alcista: SMA20 (274.02) por encima de SMA50 (255.94). |
| APP | Communication Services | 65 | BUY | $493.93 | Tendencia de corto plazo alcista: SMA20 (451.41) por encima de SMA50 (380.20). |
| CMCSA | Communication Services | 65 | BUY | $27.51 | Tendencia de corto plazo alcista: SMA20 (26.23) por encima de SMA50 (24.94). |
| CVNA | Consumer Discretionary | 51 | BUY | $79.21 | Tendencia de corto plazo alcista: SMA20 (77.08) por encima de SMA50 (71.38). |
| CRL | Health Care | 40 | BUY | $360.49 | Tendencia de corto plazo alcista: SMA20 (345.67) por encima de SMA50 (342.12). |
| TMO | Health Care | 38 | BUY | $728.06 | Tendencia de corto plazo alcista: SMA20 (702.05) por encima de SMA50 (696.23). |
| ALL | Financials | 27 | HOLD | $265.01 | Tendencia de corto plazo bajista: SMA20 (259.50) por debajo de SMA50 (260.16). |
| MAR | Consumer Discretionary | 23 | HOLD | $406.66 | Tendencia de corto plazo alcista: SMA20 (412.32) por encima de SMA50 (411.73). |
| NCLH | Consumer Discretionary | 19 | HOLD | $17.39 | Tendencia de corto plazo alcista: SMA20 (18.53) por encima de SMA50 (17.68). |
| J | Industrials | 6 | HOLD | $145.55 | Tendencia de corto plazo bajista: SMA20 (148.31) por debajo de SMA50 (150.24). |
| ROST | Consumer Discretionary | -46 | SELL | $197.81 | Tendencia de corto plazo bajista: SMA20 (197.65) por debajo de SMA50 (216.76). |
| ADSK | Information Technology | -47 | SELL | $218.59 | Tendencia de corto plazo bajista: SMA20 (227.80) por debajo de SMA50 (243.02). |
| SNDK | Information Technology | -47 | SELL | $86.34 | Tendencia de corto plazo bajista: SMA20 (90.44) por debajo de SMA50 (110.11). |
| UBER | Industrials | -47 | SELL | $58.99 | Tendencia de corto plazo bajista: SMA20 (61.49) por debajo de SMA50 (65.11). |
| WSM | Consumer Discretionary | -48 | SELL | $173.62 | Tendencia de corto plazo bajista: SMA20 (183.55) por debajo de SMA50 (220.82). |
| IP | Materials | -49 | SELL | $30.59 | Tendencia de corto plazo bajista: SMA20 (30.44) por debajo de SMA50 (32.21). |
| DVA | Health Care | -50 | SELL | $164.02 | Tendencia de corto plazo bajista: SMA20 (161.47) por debajo de SMA50 (171.11). |
| TER | Information Technology | -50 | SELL | $219.82 | Tendencia de corto plazo bajista: SMA20 (231.42) por debajo de SMA50 (250.21). |
| DECK | Consumer Discretionary | -54 | SELL | $74.45 | Tendencia de corto plazo bajista: SMA20 (76.49) por debajo de SMA50 (81.25). |
| EBAY | Consumer Discretionary | -55 | SELL | $98.20 | Tendencia de corto plazo bajista: SMA20 (103.11) por debajo de SMA50 (112.78). |
| EXPE | Consumer Discretionary | -55 | SELL | $230.63 | Tendencia de corto plazo bajista: SMA20 (243.08) por debajo de SMA50 (257.53). |
| NKE | Consumer Discretionary | -55 | SELL | $33.58 | Tendencia de corto plazo bajista: SMA20 (34.00) por debajo de SMA50 (35.83). |
| NVR | Consumer Discretionary | -58 | SELL | $4770.51 | Tendencia de corto plazo bajista: SMA20 (5195.39) por debajo de SMA50 (5633.79). |
| CDNS | Information Technology | -59 | SELL | $275.99 | Tendencia de corto plazo bajista: SMA20 (299.96) por debajo de SMA50 (311.17). |
| LEN | Consumer Discretionary | -62 | SELL | $63.21 | Tendencia de corto plazo bajista: SMA20 (71.39) por debajo de SMA50 (79.34). |

#### Detalle de razonamiento (señales destacadas)

**MRNA** (score 79, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (243.12) por encima de SMA50 (232.36).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 10.3%.
  - RSI 47: zona neutral.
**CDW** (score 77, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (179.83) por encima de SMA50 (170.04).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 12.9%.
  - RSI 54: zona neutral.
**MPWR** (score 75, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (1397.05) por encima de SMA50 (1318.66).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 10.3%.
  - RSI 58: zona neutral.
**GNRC** (score 72, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (223.25) por encima de SMA50 (206.73).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 17.1%.
  - RSI 64: zona neutral.
**PWR** (score 72, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (641.14) por encima de SMA50 (610.33).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 13.4%.
  - RSI 63: zona neutral.
**AKAM** (score 71, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (111.31) por encima de SMA50 (97.96).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 11.9%.
  - RSI 65: zona neutral.
**PANW** (score 71, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (463.05) por encima de SMA50 (395.65).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 17.9%.
  - RSI 65: zona neutral.
**FFIV** (score 69, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (414.45) por encima de SMA50 (377.97).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 16.0%.
  - RSI 68: zona neutral.
**GEN** (score 69, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (31.80) por encima de SMA50 (29.75).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 7.0%.
  - RSI 53: zona neutral.
**FTNT** (score 68, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (179.83) por encima de SMA50 (157.15).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 23.2%.
  - RSI 70: zona neutral.
**META** (score 68, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (681.28) por encima de SMA50 (648.62).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 9.5%.
  - RSI 67: zona neutral.
**PLTR** (score 67, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (190.70) por encima de SMA50 (181.13).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 17.8%.
  - RSI 72: sobrecompra, riesgo de corrección.
**IBM** (score 66, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (274.02) por encima de SMA50 (255.94).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 5.0%.
  - RSI 48: zona neutral.
**APP** (score 65, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (451.41) por encima de SMA50 (380.20).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 14.4%.
  - RSI 75: sobrecompra, riesgo de corrección.
**CMCSA** (score 65, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (26.23) por encima de SMA50 (24.94).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 5.4%.
  - RSI 52: zona neutral.
**CVNA** (score 51, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (77.08) por encima de SMA50 (71.38).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 1.3%.
  - RSI 55: zona neutral.
**CRL** (score 40, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (345.67) por encima de SMA50 (342.12).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 12.1%.
  - RSI 64: zona neutral.
**TMO** (score 38, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (702.05) por encima de SMA50 (696.23).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 8.4%.
  - RSI 56: zona neutral.
**ALL** (score 27, señal HOLD)
  - Tendencia de corto plazo bajista: SMA20 (259.50) por debajo de SMA50 (260.16).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 6.1%.
  - RSI 48: zona neutral.
**MAR** (score 23, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (412.32) por encima de SMA50 (411.73).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -0.7%.
  - RSI 27: sobreventa, posible rebote.
**NCLH** (score 19, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (18.53) por encima de SMA50 (17.68).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -4.4%.
  - RSI 45: zona neutral.
**J** (score 6, señal HOLD)
  - Tendencia de corto plazo bajista: SMA20 (148.31) por debajo de SMA50 (150.24).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -1.5%.
  - RSI 32: zona neutral.
**ROST** (score -46, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (197.65) por debajo de SMA50 (216.76).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: 2.5%.
  - RSI 56: zona neutral.
**ADSK** (score -47, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (227.80) por debajo de SMA50 (243.02).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -3.2%.
  - RSI 29: sobreventa, posible rebote.
**SNDK** (score -47, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (90.44) por debajo de SMA50 (110.11).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: 0.2%.
  - RSI 46: zona neutral.
**UBER** (score -47, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (61.49) por debajo de SMA50 (65.11).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -2.1%.
  - RSI 35: zona neutral.
**WSM** (score -48, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (183.55) por debajo de SMA50 (220.82).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -3.3%.
  - RSI 31: zona neutral.
**IP** (score -49, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (30.44) por debajo de SMA50 (32.21).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: 0.1%.
  - RSI 49: zona neutral.
**DVA** (score -50, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (161.47) por debajo de SMA50 (171.11).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: 1.8%.
  - RSI 59: zona neutral.
**TER** (score -50, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (231.42) por debajo de SMA50 (250.21).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -0.1%.
  - RSI 49: zona neutral.
**DECK** (score -54, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (76.49) por debajo de SMA50 (81.25).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -2.1%.
  - RSI 46: zona neutral.
**EBAY** (score -55, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (103.11) por debajo de SMA50 (112.78).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -5.2%.
  - RSI 33: zona neutral.
**EXPE** (score -55, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (243.08) por debajo de SMA50 (257.53).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -4.2%.
  - RSI 37: zona neutral.
**NKE** (score -55, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (34.00) por debajo de SMA50 (35.83).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -2.7%.
  - RSI 45: zona neutral.
**NVR** (score -58, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (5195.39) por debajo de SMA50 (5633.79).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -8.3%.
  - RSI 22: sobreventa, posible rebote.
**CDNS** (score -59, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (299.96) por debajo de SMA50 (311.17).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -9.7%.
  - RSI 35: zona neutral.
**LEN** (score -62, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (71.39) por debajo de SMA50 (79.34).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -13.3%.
  - RSI 20: sobreventa, posible rebote.

---
_Generado automáticamente el 2026-12-29T20:01:46.454Z. Fuente de datos: Yahoo Finance (público, retrasado). No constituye asesoría financiera._
## Análisis cualitativo de cierre (agente con búsqueda web)

Resumen del día: la búsqueda web no devolvió una crónica confiable del cierre del 2026-12-29 (los resultados eran del 29-12-2025 o de fechas anteriores de 2026), así que no se atribuye una causa concreta al movimiento de los índices. Con datos propios del bot: VIX 15.64 (calma), régimen ALCISTA, y el valor combinado de la cartera casi no cambió (~-0.1% en el día; Core $705.24, Satellite $277.18).

### Core (largo plazo)
- **JNJ**: no se encontró noticia de hoy (los resultados traían precios de noviembre y notas de 2025/2026 sin fecha del día). Se mantiene el veredicto NEUTRAL de research-notes y su gatillo de venta (payout ratio >100% haría insostenible el dividendo); esto motivó la alerta por email.

### Satellite (técnico)
- Sin noticias relevantes verificables para los tickers de "Señales destacadas" ni trades hoy.

### Fuentes
- [How major US stock indexes fared Monday, 12/29/2025](https://wtop.com/news/2025/12/how-major-us-stock-indexes-fared-monday-12-29-2025) (año anterior, solo referencia; no aplica a hoy)
- [Johnson & Johnson (JNJ) — Trefis](https://www.trefis.com/data/companies/JNJ?from=section_ticker) (sin dato del día)

⚠️ Este análisis cualitativo es generado por un agente con búsqueda web, no está validado por backtest, y sigue siendo parte de una simulación 100% educativa — no es asesoría financiera real.
