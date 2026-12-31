# Reporte diario de inversión (simulado) — 2026-12-31

> ⚠️ **Simulación educativa con dinero ficticio.** No es asesoría financiera real ni una recomendación de inversión. No constituye asesoría financiera.

## Resumen combinado (core + satellite)

- Capital inicial total: $1000.00
- Valor total hoy: **$968.34**
- P&L acumulado: $-31.66 (-3.17%)
- Core (70%, largo plazo): $695.81 (-0.60%) | Satellite (30%, técnico): $272.53 (-9.16%)

**Régimen de mercado: BAJISTA** (benchmark vs su SMA200) — _solo informativo, no bloquea trades del satellite: lo probamos como filtro y empeoró el resultado fuera de muestra (ver validación multi-régimen)._

## Panorama de riesgo macro (contexto, no predicción)

- **VIX**: 18.42 — CALMA (Dentro del rango histórico normal.) Variación 10d: -2.0 pts.
- **Curva de rendimientos (10 años vs 3 meses)**: +0.89 pts — normal (sin inversión).
- **Spread de crédito (proxy HYG vs LQD, 20d)**: 0.40 pts — normal.
- **Índice dólar (DXY)**: 107.44 (variación 10d: +1.39)

## 🏛️ Core — largo plazo, dividendos (70% del capital)

Comprado una sola vez, en partes iguales, en empresas de calidad con dividendo real. No se tradea con señales técnicas diarias — la lógica acá es "ser dueño y aguantar", no "adivinar el próximo movimiento".

| Ticker | Sector | Shares | Costo prom. | Precio actual | Valor total | % del sleeve | P&L no realizado | Último dividendo (de la empresa) | Cobrado este año | Cobrado desde el inicio |
|---|---|---|---|---|---|---|---|---|---|---|
| JNJ | Health Care | 0.270 | $259.61 | $256.55 | $69.17 | 9.9% | $-0.83 (-1.18%) | $1.3400/acción (2026-11-24) | $0.00 | $0.00 |
| PG | Consumer Staples | 0.442 | $158.20 | $172.35 | $76.26 | 11.0% | $6.26 (+8.94%) | $1.0890/acción (2026-10-23) | $0.00 | $0.00 |
| KO | Consumer Staples | 0.755 | $92.72 | $93.35 | $70.47 | 10.1% | $0.47 (+0.67%) | $0.5300/acción (2026-12-01) | $0.00 | $0.00 |
| XOM | Energy | 0.395 | $177.30 | $162.90 | $64.31 | 9.2% | $-5.69 (-8.12%) | $1.0700/acción (2026-11-16) | $0.00 | $0.00 |
| CVX | Energy | 0.311 | $224.78 | $214.73 | $66.87 | 9.6% | $-3.13 (-4.47%) | $1.7800/acción (2026-11-18) | $0.00 | $0.00 |
| JPM | Financials | 0.209 | $335.73 | $305.32 | $63.66 | 9.1% | $-6.34 (-9.06%) | $1.6500/acción (2026-10-06) | $0.00 | $0.00 |
| MSFT | Information Technology | 0.131 | $532.73 | $456.33 | $59.96 | 8.6% | $-10.04 (-14.34%) | $0.9800/acción (2026-11-19) | $0.00 | $0.00 |
| V | Financials | 0.172 | $406.96 | $435.06 | $74.83 | 10.8% | $4.83 (+6.90%) | $0.7800/acción (2026-11-10) | $0.00 | $0.00 |
| LMT | Industrials | 0.127 | $549.38 | $628.15 | $80.04 | 11.5% | $10.04 (+14.34%) | $3.6000/acción (2026-12-01) | $0.00 | $0.00 |
| TXN | Information Technology | 0.249 | $279.65 | $281.98 | $70.23 | 10.1% | $0.58 (+0.83%) | $1.5200/acción (2026-10-30) | $0.00 | $0.00 |

**Dividendos acumulados desde el inicio: $0.00**

## 🛰️ Satellite — técnico, corto/mediano plazo (30% del capital)

El motor multi-factor sobre el S&P 500 completo (SMA, momentum, RSI). ⚠️ Esta porción **no tiene edge validado fuera de muestra** — ver `GRADUATION_CRITERIA.md`. Es la parte de aprendizaje/experimentación, con riesgo acotado al 30% del capital.

| Ticker | Sector | Shares | Costo prom. | Precio actual | Valor total | % del sleeve | P&L no realizado |
|---|---|---|---|---|---|---|---|
| TMO | Health Care | 0.114 | $690.08 | $716.49 | $82.01 | 30.1% | $3.02 (+3.83%) |
| CRL | Health Care | 0.062 | $339.66 | $355.45 | $22.08 | 8.1% | $0.98 (+4.65%) |
| MAR | Consumer Discretionary | 0.027 | $396.80 | $398.97 | $10.63 | 3.9% | $0.06 (+0.55%) |
| J | Industrials | 0.327 | $154.68 | $141.74 | $46.32 | 17.0% | $-4.23 (-8.37%) |
| ALL | Financials | 0.038 | $268.70 | $261.99 | $9.88 | 3.6% | $-0.25 (-2.50%) |
| CVNA | Consumer Discretionary | 0.566 | $76.03 | $77.68 | $43.99 | 16.1% | $0.94 (+2.18%) |
| NCLH | Consumer Discretionary | 1.385 | $18.98 | $16.97 | $23.50 | 8.6% | $-2.79 (-10.62%) |
| APP | Communication Services | 0.023 | $439.25 | $494.10 | $11.44 | 4.2% | $1.27 (+12.49%) |

### Concentración y correlación (informativo)

- Posiciones: 8 · N efectivo por peso (1/HHI): **5.12**
- Correlación promedio entre posiciones (retornos diarios, últimas 60 ruedas): **0.23** → N efectivo ajustado por correlación: **2.64**
- Por sector: Health Care 42% · Consumer Discretionary 31% · Industrials 19% · Communication Services 5% · Financials 4%

_Solo mide el riesgo; no cambia decisiones. Un tope sectorial y otras formas de diversificar ya se probaron y empeoraron el resultado fuera de muestra (ver `GRADUATION_CRITERIA.md`)._

### Movimientos ejecutados hoy

_No se ejecutaron movimientos hoy._

### Señales destacadas (top 15 + posiciones abiertas, de 503 tickers evaluados)

| Ticker | Sector | Score | Señal | Precio | Motivo principal |
|---|---|---|---|---|---|
| MRNA | Health Care | 74 | BUY | $252.16 | Tendencia de corto plazo alcista: SMA20 (244.19) por encima de SMA50 (233.23). |
| GEN | Information Technology | 70 | BUY | $34.40 | Tendencia de corto plazo alcista: SMA20 (32.18) por encima de SMA50 (30.19). |
| CMG | Consumer Discretionary | 68 | BUY | $36.58 | Tendencia de corto plazo alcista: SMA20 (37.48) por encima de SMA50 (35.48). |
| APP | Communication Services | 66 | BUY | $494.10 | Tendencia de corto plazo alcista: SMA20 (458.36) por encima de SMA50 (389.16). |
| AKAM | Information Technology | 64 | BUY | $122.39 | Tendencia de corto plazo alcista: SMA20 (114.14) por encima de SMA50 (99.39). |
| P | Information Technology | 64 | BUY | $136.16 | Tendencia de corto plazo alcista: SMA20 (123.98) por encima de SMA50 (116.26). |
| PLTR | Information Technology | 63 | BUY | $210.09 | Tendencia de corto plazo alcista: SMA20 (193.69) por encima de SMA50 (181.88). |
| DIS | Communication Services | 63 | BUY | $132.69 | Tendencia de corto plazo alcista: SMA20 (131.51) por encima de SMA50 (123.00). |
| CMCSA | Communication Services | 62 | BUY | $27.17 | Tendencia de corto plazo alcista: SMA20 (26.43) por encima de SMA50 (25.14). |
| GE | Industrials | 62 | BUY | $339.90 | Tendencia de corto plazo alcista: SMA20 (342.06) por encima de SMA50 (327.68). |
| IBM | Information Technology | 62 | BUY | $279.33 | Tendencia de corto plazo alcista: SMA20 (277.32) por encima de SMA50 (257.74). |
| ANET | Information Technology | 61 | HOLD | $228.07 | Tendencia de corto plazo alcista: SMA20 (211.82) por encima de SMA50 (193.39). |
| CSCO | Information Technology | 61 | HOLD | $134.58 | Tendencia de corto plazo alcista: SMA20 (123.99) por encima de SMA50 (109.84). |
| CDW | Information Technology | 60 | BUY | $185.92 | Tendencia de corto plazo alcista: SMA20 (181.32) por encima de SMA50 (171.43). |
| FTNT | Information Technology | 60 | HOLD | $213.34 | Tendencia de corto plazo alcista: SMA20 (186.59) por encima de SMA50 (158.88). |
| CVNA | Consumer Discretionary | 47 | BUY | $77.68 | Tendencia de corto plazo alcista: SMA20 (77.62) por encima de SMA50 (72.12). |
| ALL | Financials | 26 | HOLD | $261.99 | Tendencia de corto plazo bajista: SMA20 (259.37) por debajo de SMA50 (260.76). |
| MAR | Consumer Discretionary | 20 | HOLD | $398.97 | Tendencia de corto plazo bajista: SMA20 (410.05) por debajo de SMA50 (412.18). |
| CRL | Health Care | 15 | HOLD | $355.45 | Tendencia de corto plazo alcista: SMA20 (346.15) por encima de SMA50 (344.15). |
| TMO | Health Care | 14 | HOLD | $716.49 | Tendencia de corto plazo alcista: SMA20 (705.27) por encima de SMA50 (697.77). |
| NCLH | Consumer Discretionary | 10 | HOLD | $16.97 | Tendencia de corto plazo alcista: SMA20 (18.38) por encima de SMA50 (17.77). |
| J | Industrials | 4 | HOLD | $141.74 | Tendencia de corto plazo bajista: SMA20 (147.51) por debajo de SMA50 (150.40). |
| MRVL | Information Technology | -59 | SELL | $155.17 | Tendencia de corto plazo bajista: SMA20 (157.94) por debajo de SMA50 (165.54). |
| WSM | Consumer Discretionary | -59 | SELL | $169.60 | Tendencia de corto plazo bajista: SMA20 (181.18) por debajo de SMA50 (217.64). |
| LEN | Consumer Discretionary | -60 | SELL | $60.52 | Tendencia de corto plazo bajista: SMA20 (69.47) por debajo de SMA50 (78.67). |
| ROST | Consumer Discretionary | -60 | SELL | $195.15 | Tendencia de corto plazo bajista: SMA20 (196.24) por debajo de SMA50 (215.09). |
| EBAY | Consumer Discretionary | -61 | SELL | $95.29 | Tendencia de corto plazo bajista: SMA20 (101.80) por debajo de SMA50 (111.78). |
| VRT | Industrials | -61 | SELL | $176.26 | Tendencia de corto plazo bajista: SMA20 (182.89) por debajo de SMA50 (193.11). |
| TWLO | Information Technology | -62 | SELL | $173.13 | Tendencia de corto plazo bajista: SMA20 (176.91) por debajo de SMA50 (197.72). |
| CDNS | Information Technology | -64 | SELL | $267.78 | Tendencia de corto plazo bajista: SMA20 (296.15) por debajo de SMA50 (309.12). |
| ORCL | Information Technology | -66 | SELL | $110.35 | Tendencia de corto plazo bajista: SMA20 (109.20) por debajo de SMA50 (115.52). |
| AMAT | Information Technology | -67 | SELL | $285.35 | Tendencia de corto plazo bajista: SMA20 (308.49) por debajo de SMA50 (340.08). |
| LRCX | Information Technology | -69 | SELL | $171.69 | Tendencia de corto plazo bajista: SMA20 (185.61) por debajo de SMA50 (205.23). |
| CIEN | Information Technology | -75 | SELL | $254.25 | Tendencia de corto plazo bajista: SMA20 (268.33) por debajo de SMA50 (279.75). |
| FICO | Information Technology | -75 | SELL | $592.02 | Tendencia de corto plazo bajista: SMA20 (630.93) por debajo de SMA50 (682.37). |
| SNDK | Information Technology | -76 | SELL | $83.65 | Tendencia de corto plazo bajista: SMA20 (89.71) por debajo de SMA50 (106.66). |
| TER | Information Technology | -81 | SELL | $213.72 | Tendencia de corto plazo bajista: SMA20 (228.51) por debajo de SMA50 (245.41). |

#### Detalle de razonamiento (señales destacadas)

**MRNA** (score 74, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (244.19) por encima de SMA50 (233.23).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 14.2%.
  - RSI 56: zona neutral.
**GEN** (score 70, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (32.18) por encima de SMA50 (30.19).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 13.3%.
  - RSI 67: zona neutral.
**CMG** (score 68, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (37.48) por encima de SMA50 (35.48).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 3.1%.
  - RSI 36: zona neutral.
**APP** (score 66, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (458.36) por encima de SMA50 (389.16).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 10.2%.
  - RSI 74: sobrecompra, riesgo de corrección.
**AKAM** (score 64, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (114.14) por encima de SMA50 (99.39).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 10.9%.
  - RSI 76: sobrecompra, riesgo de corrección.
**P** (score 64, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (123.98) por encima de SMA50 (116.26).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 12.4%.
  - RSI 76: sobrecompra, riesgo de corrección.
**PLTR** (score 63, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (193.69) por encima de SMA50 (181.88).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 14.8%.
  - RSI 79: sobrecompra, riesgo de corrección.
**DIS** (score 63, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (131.51) por encima de SMA50 (123.00).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 5.1%.
  - RSI 53: zona neutral.
**CMCSA** (score 62, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (26.43) por encima de SMA50 (25.14).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 6.2%.
  - RSI 61: zona neutral.
**GE** (score 62, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (342.06) por encima de SMA50 (327.68).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 6.3%.
  - RSI 53: zona neutral.
**IBM** (score 62, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (277.32) por encima de SMA50 (257.74).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 4.3%.
  - RSI 51: zona neutral.
**ANET** (score 61, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (211.82) por encima de SMA50 (193.39).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 11.7%.
  - RSI 81: sobrecompra, riesgo de corrección.
  - Compra bloqueada por sobrecompra extrema (RSI 81 >= 80): se espera una corrección antes de entrar.
**CSCO** (score 61, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (123.99) por encima de SMA50 (109.84).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 12.0%.
  - RSI 82: sobrecompra, riesgo de corrección.
  - Compra bloqueada por sobrecompra extrema (RSI 82 >= 80): se espera una corrección antes de entrar.
**CDW** (score 60, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (181.32) por encima de SMA50 (171.43).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 7.0%.
  - RSI 69: zona neutral.
**FTNT** (score 60, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (186.59) por encima de SMA50 (158.88).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 22.5%.
  - RSI 89: sobrecompra, riesgo de corrección.
  - Compra bloqueada por sobrecompra extrema (RSI 89 >= 80): se espera una corrección antes de entrar.
**CVNA** (score 47, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (77.62) por encima de SMA50 (72.12).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 1.2%.
  - RSI 62: zona neutral.
**ALL** (score 26, señal HOLD)
  - Tendencia de corto plazo bajista: SMA20 (259.37) por debajo de SMA50 (260.76).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 7.0%.
  - RSI 52: zona neutral.
**MAR** (score 20, señal HOLD)
  - Tendencia de corto plazo bajista: SMA20 (410.05) por debajo de SMA50 (412.18).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 0.8%.
  - RSI 30: zona neutral.
**CRL** (score 15, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (346.15) por encima de SMA50 (344.15).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 4.9%.
  - RSI 75: sobrecompra, riesgo de corrección.
**TMO** (score 14, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (705.27) por encima de SMA50 (697.77).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 2.6%.
  - RSI 71: sobrecompra, riesgo de corrección.
**NCLH** (score 10, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (18.38) por encima de SMA50 (17.77).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -5.1%.
  - RSI 37: zona neutral.
**J** (score 4, señal HOLD)
  - Tendencia de corto plazo bajista: SMA20 (147.51) por debajo de SMA50 (150.40).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -0.3%.
  - RSI 32: zona neutral.
**MRVL** (score -59, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (157.94) por debajo de SMA50 (165.54).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -2.5%.
  - RSI 58: zona neutral.
**WSM** (score -59, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (181.18) por debajo de SMA50 (217.64).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -7.0%.
  - RSI 30: sobreventa, posible rebote.
**LEN** (score -60, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (69.47) por debajo de SMA50 (78.67).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -13.5%.
  - RSI 8: sobreventa, posible rebote.
**ROST** (score -60, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (196.24) por debajo de SMA50 (215.09).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -1.4%.
  - RSI 60: zona neutral.
**EBAY** (score -61, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (101.80) por debajo de SMA50 (111.78).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -5.8%.
  - RSI 39: zona neutral.
**VRT** (score -61, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (182.89) por debajo de SMA50 (193.11).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -2.7%.
  - RSI 54: zona neutral.
**TWLO** (score -62, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (176.91) por debajo de SMA50 (197.72).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -3.3%.
  - RSI 54: zona neutral.
**CDNS** (score -64, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (296.15) por debajo de SMA50 (309.12).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -12.8%.
  - RSI 35: zona neutral.
**ORCL** (score -66, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (109.20) por debajo de SMA50 (115.52).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -1.8%.
  - RSI 67: zona neutral.
**AMAT** (score -67, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (308.49) por debajo de SMA50 (340.08).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -6.4%.
  - RSI 46: zona neutral.
**LRCX** (score -69, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (185.61) por debajo de SMA50 (205.23).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -7.1%.
  - RSI 46: zona neutral.
**CIEN** (score -75, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (268.33) por debajo de SMA50 (279.75).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -9.0%.
  - RSI 58: zona neutral.
**FICO** (score -75, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (630.93) por debajo de SMA50 (682.37).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -10.0%.
  - RSI 42: zona neutral.
**SNDK** (score -76, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (89.71) por debajo de SMA50 (106.66).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -9.1%.
  - RSI 47: zona neutral.
**TER** (score -81, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (228.51) por debajo de SMA50 (245.41).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -10.1%.
  - RSI 51: zona neutral.

---
_Generado automáticamente el 2026-12-31T20:01:58.817Z. Fuente de datos: Yahoo Finance (público, retrasado). No constituye asesoría financiera._
## Análisis cualitativo de cierre (agente con búsqueda web)

Las búsquedas web no devolvieron cobertura fechada del 2026-12-31 (cierre de S&P 500/Nasdaq ni noticias puntuales de los tickers del core o del satellite); los resultados eran de otras fechas. Por eso no se atribuye el movimiento del día a ninguna noticia concreta y no se mencionan tickers individuales. Datos propios del reporte: el total combinado cayó -0.75% en el día ($975.70 → $968.34), con régimen BAJISTA, VIX 18.42 (calma) y sin trades en el satellite.

### Core (largo plazo)
Sin noticias relevantes verificadas hoy.

### Satellite (técnico)
Sin noticias relevantes verificadas hoy.

### Fuentes
- Sin fuentes utilizables para la fecha de hoy (las búsquedas no devolvieron artículos del 2026-12-31).

⚠️ Este análisis cualitativo es generado por un agente con búsqueda web, no está validado por backtest, y sigue siendo parte de una simulación 100% educativa — no es asesoría financiera real.
