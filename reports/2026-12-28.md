# Reporte diario de inversión (simulado) — 2026-12-28

> ⚠️ **Simulación educativa con dinero ficticio.** No es asesoría financiera real ni una recomendación de inversión. No constituye asesoría financiera.

## Resumen combinado (core + satellite)

- Capital inicial total: $1000.00
- Valor total hoy: **$983.52**
- P&L acumulado: $-16.48 (-1.65%)
- Core (70%, largo plazo): $705.06 (+0.72%) | Satellite (30%, técnico): $278.47 (-7.18%)

**Régimen de mercado: ALCISTA** (benchmark vs su SMA200) — _solo informativo, no bloquea trades del satellite: lo probamos como filtro y empeoró el resultado fuera de muestra (ver validación multi-régimen)._

## Panorama de riesgo macro (contexto, no predicción)

- **VIX**: 15.64 — CALMA (Dentro del rango histórico normal.) Variación 10d: -9.0 pts.
- **Curva de rendimientos (10 años vs 3 meses)**: +0.72 pts — normal (sin inversión).
- **Spread de crédito (proxy HYG vs LQD, 20d)**: 0.64 pts — normal.
- **Índice dólar (DXY)**: 106.40 (variación 10d: +0.48)

## 🏛️ Core — largo plazo, dividendos (70% del capital)

Comprado una sola vez, en partes iguales, en empresas de calidad con dividendo real. No se tradea con señales técnicas diarias — la lógica acá es "ser dueño y aguantar", no "adivinar el próximo movimiento".

| Ticker | Sector | Shares | Costo prom. | Precio actual | Valor total | % del sleeve | P&L no realizado | Último dividendo (de la empresa) | Cobrado este año | Cobrado desde el inicio |
|---|---|---|---|---|---|---|---|---|---|---|
| JNJ | Health Care | 0.270 | $259.61 | $260.21 | $70.16 | 10.0% | $0.16 (+0.23%) | $1.3400/acción (2026-11-24) | $0.00 | $0.00 |
| PG | Consumer Staples | 0.442 | $158.20 | $175.72 | $77.75 | 11.0% | $7.75 (+11.07%) | $1.0890/acción (2026-10-23) | $0.00 | $0.00 |
| KO | Consumer Staples | 0.755 | $92.72 | $94.97 | $71.69 | 10.2% | $1.69 (+2.42%) | $0.5300/acción (2026-12-01) | $0.00 | $0.00 |
| XOM | Energy | 0.395 | $177.30 | $161.04 | $63.58 | 9.0% | $-6.42 (-9.17%) | $1.0700/acción (2026-11-16) | $0.00 | $0.00 |
| CVX | Energy | 0.311 | $224.78 | $212.74 | $66.25 | 9.4% | $-3.75 (-5.36%) | $1.7800/acción (2026-11-18) | $0.00 | $0.00 |
| JPM | Financials | 0.209 | $335.73 | $311.34 | $64.91 | 9.2% | $-5.09 (-7.26%) | $1.6500/acción (2026-10-06) | $0.00 | $0.00 |
| MSFT | Information Technology | 0.131 | $532.73 | $464.39 | $61.02 | 8.7% | $-8.98 (-12.83%) | $0.9800/acción (2026-11-19) | $0.00 | $0.00 |
| V | Financials | 0.172 | $406.96 | $446.85 | $76.86 | 10.9% | $6.86 (+9.80%) | $0.7800/acción (2026-11-10) | $0.00 | $0.00 |
| LMT | Industrials | 0.127 | $549.38 | $625.11 | $79.65 | 11.3% | $9.65 (+13.79%) | $3.6000/acción (2026-12-01) | $0.00 | $0.00 |
| TXN | Information Technology | 0.249 | $279.65 | $293.79 | $73.17 | 10.4% | $3.52 (+5.06%) | $1.5200/acción (2026-10-30) | $0.00 | $0.00 |

**Dividendos acumulados desde el inicio: $0.00**

## 🛰️ Satellite — técnico, corto/mediano plazo (30% del capital)

El motor multi-factor sobre el S&P 500 completo (SMA, momentum, RSI). ⚠️ Esta porción **no tiene edge validado fuera de muestra** — ver `GRADUATION_CRITERIA.md`. Es la parte de aprendizaje/experimentación, con riesgo acotado al 30% del capital.

| Ticker | Sector | Shares | Costo prom. | Precio actual | Valor total | % del sleeve | P&L no realizado |
|---|---|---|---|---|---|---|---|
| TMO | Health Care | 0.114 | $690.08 | $726.42 | $83.14 | 29.9% | $4.16 (+5.27%) |
| CRL | Health Care | 0.062 | $339.66 | $360.86 | $22.42 | 8.1% | $1.32 (+6.24%) |
| MAR | Consumer Discretionary | 0.027 | $396.80 | $405.67 | $10.80 | 3.9% | $0.24 (+2.24%) |
| J | Industrials | 0.327 | $154.68 | $147.16 | $48.09 | 17.3% | $-2.46 (-4.86%) |
| ALL | Financials | 0.038 | $268.70 | $263.78 | $9.95 | 3.6% | $-0.19 (-1.83%) |
| CVNA | Consumer Discretionary | 0.566 | $76.03 | $79.82 | $45.20 | 16.2% | $2.15 (+4.98%) |
| NCLH | Consumer Discretionary | 1.385 | $18.98 | $17.77 | $24.62 | 8.8% | $-1.67 (-6.35%) |
| APP | Communication Services | 0.023 | $439.25 | $498.98 | $11.55 | 4.1% | $1.38 (+13.60%) |

### Concentración y correlación (informativo)

- Posiciones: 8 · N efectivo por peso (1/HHI): **5.14**
- Correlación promedio entre posiciones (retornos diarios, últimas 60 ruedas): **0.21** → N efectivo ajustado por correlación: **2.73**
- Por sector: Health Care 41% · Consumer Discretionary 32% · Industrials 19% · Communication Services 5% · Financials 4%

_Solo mide el riesgo; no cambia decisiones. Un tope sectorial y otras formas de diversificar ya se probaron y empeoraron el resultado fuera de muestra (ver `GRADUATION_CRITERIA.md`)._

### Movimientos ejecutados hoy

_No se ejecutaron movimientos hoy._

### Señales destacadas (top 15 + posiciones abiertas, de 503 tickers evaluados)

| Ticker | Sector | Score | Señal | Precio | Motivo principal |
|---|---|---|---|---|---|
| CDW | Information Technology | 77 | BUY | $188.91 | Tendencia de corto plazo alcista: SMA20 (178.94) por encima de SMA50 (169.28). |
| GNRC | Industrials | 72 | BUY | $239.26 | Tendencia de corto plazo alcista: SMA20 (222.12) por encima de SMA50 (205.74). |
| PANW | Information Technology | 70 | BUY | $498.56 | Tendencia de corto plazo alcista: SMA20 (457.82) por encima de SMA50 (392.32). |
| FFIV | Information Technology | 69 | BUY | $447.54 | Tendencia de corto plazo alcista: SMA20 (407.95) por encima de SMA50 (377.64). |
| PWR | Industrials | 69 | BUY | $669.42 | Tendencia de corto plazo alcista: SMA20 (637.56) por encima de SMA50 (609.61). |
| FTNT | Information Technology | 65 | BUY | $202.50 | Tendencia de corto plazo alcista: SMA20 (176.66) por encima de SMA50 (156.38). |
| MOS | Materials | 64 | BUY | $22.47 | Tendencia de corto plazo alcista: SMA20 (21.30) por encima de SMA50 (20.33). |
| AKAM | Information Technology | 62 | BUY | $117.27 | Tendencia de corto plazo alcista: SMA20 (109.93) por encima de SMA50 (97.29). |
| CSCO | Information Technology | 62 | HOLD | $132.36 | Tendencia de corto plazo alcista: SMA20 (118.71) por encima de SMA50 (108.11). |
| ANET | Information Technology | 61 | HOLD | $234.46 | Tendencia de corto plazo alcista: SMA20 (205.94) por encima de SMA50 (190.33). |
| CPAY | Financials | 61 | BUY | $470.02 | Tendencia de corto plazo alcista: SMA20 (457.33) por encima de SMA50 (440.96). |
| CRWD | Information Technology | 61 | BUY | $258.00 | Tendencia de corto plazo alcista: SMA20 (246.81) por encima de SMA50 (239.25). |
| PLTR | Information Technology | 61 | BUY | $207.02 | Tendencia de corto plazo alcista: SMA20 (188.76) por encima de SMA50 (180.71). |
| APP | Communication Services | 60 | HOLD | $498.98 | Tendencia de corto plazo alcista: SMA20 (447.15) por encima de SMA50 (375.64). |
| MPWR | Information Technology | 60 | BUY | $1430.77 | Tendencia de corto plazo alcista: SMA20 (1391.07) por encima de SMA50 (1314.17). |
| CVNA | Consumer Discretionary | 49 | BUY | $79.82 | Tendencia de corto plazo alcista: SMA20 (76.67) por encima de SMA50 (70.97). |
| CRL | Health Care | 42 | BUY | $360.86 | Tendencia de corto plazo alcista: SMA20 (344.95) por encima de SMA50 (340.90). |
| TMO | Health Care | 36 | BUY | $726.42 | Tendencia de corto plazo alcista: SMA20 (699.98) por encima de SMA50 (695.44). |
| ALL | Financials | 27 | HOLD | $263.78 | Tendencia de corto plazo bajista: SMA20 (259.55) por debajo de SMA50 (259.80). |
| MAR | Consumer Discretionary | 15 | HOLD | $405.67 | Tendencia de corto plazo alcista: SMA20 (413.01) por encima de SMA50 (411.33). |
| NCLH | Consumer Discretionary | 11 | HOLD | $17.77 | Tendencia de corto plazo alcista: SMA20 (18.53) por encima de SMA50 (17.64). |
| J | Industrials | 2 | HOLD | $147.16 | Tendencia de corto plazo bajista: SMA20 (148.26) por debajo de SMA50 (150.15). |
| DVA | Health Care | -48 | SELL | $166.28 | Tendencia de corto plazo bajista: SMA20 (161.58) por debajo de SMA50 (171.59). |
| LVS | Consumer Discretionary | -48 | SELL | $36.65 | Tendencia de corto plazo bajista: SMA20 (36.44) por debajo de SMA50 (37.77). |
| CRM | Information Technology | -49 | SELL | $155.23 | Tendencia de corto plazo bajista: SMA20 (169.22) por debajo de SMA50 (199.08). |
| WSM | Consumer Discretionary | -50 | SELL | $175.23 | Tendencia de corto plazo bajista: SMA20 (185.20) por debajo de SMA50 (222.35). |
| DECK | Consumer Discretionary | -51 | SELL | $74.87 | Tendencia de corto plazo bajista: SMA20 (76.94) por debajo de SMA50 (81.47). |
| INTU | Information Technology | -51 | SELL | $279.86 | Tendencia de corto plazo bajista: SMA20 (276.82) por debajo de SMA50 (306.74). |
| NKE | Consumer Discretionary | -52 | SELL | $33.69 | Tendencia de corto plazo bajista: SMA20 (34.11) por debajo de SMA50 (35.89). |
| TER | Information Technology | -53 | SELL | $224.14 | Tendencia de corto plazo bajista: SMA20 (232.07) por debajo de SMA50 (252.23). |
| ADSK | Information Technology | -54 | SELL | $216.80 | Tendencia de corto plazo bajista: SMA20 (228.95) por debajo de SMA50 (243.45). |
| AMAT | Information Technology | -55 | SELL | $302.45 | Tendencia de corto plazo bajista: SMA20 (315.11) por debajo de SMA50 (347.07). |
| CDNS | Information Technology | -57 | SELL | $277.12 | Tendencia de corto plazo bajista: SMA20 (301.44) por debajo de SMA50 (312.02). |
| NVR | Consumer Discretionary | -60 | SELL | $4838.50 | Tendencia de corto plazo bajista: SMA20 (5249.45) por debajo de SMA50 (5656.64). |
| LEN | Consumer Discretionary | -61 | SELL | $64.11 | Tendencia de corto plazo bajista: SMA20 (72.36) por debajo de SMA50 (79.62). |
| EBAY | Consumer Discretionary | -62 | SELL | $97.14 | Tendencia de corto plazo bajista: SMA20 (103.64) por debajo de SMA50 (113.20). |
| EXPE | Consumer Discretionary | -69 | SELL | $232.76 | Tendencia de corto plazo bajista: SMA20 (243.95) por debajo de SMA50 (258.68). |

#### Detalle de razonamiento (señales destacadas)

**CDW** (score 77, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (178.94) por encima de SMA50 (169.28).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 12.6%.
  - RSI 55: zona neutral.
**GNRC** (score 72, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (222.12) por encima de SMA50 (205.74).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 16.4%.
  - RSI 63: zona neutral.
**PANW** (score 70, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (457.82) por encima de SMA50 (392.32).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 13.4%.
  - RSI 66: zona neutral.
**FFIV** (score 69, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (407.95) por encima de SMA50 (377.64).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 12.2%.
  - RSI 69: zona neutral.
**PWR** (score 69, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (637.56) por encima de SMA50 (609.61).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 12.3%.
  - RSI 63: zona neutral.
**FTNT** (score 65, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (176.66) por encima de SMA50 (156.38).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 17.0%.
  - RSI 74: sobrecompra, riesgo de corrección.
**MOS** (score 64, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (21.30) por encima de SMA50 (20.33).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 8.7%.
  - RSI 67: zona neutral.
**AKAM** (score 62, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (109.93) por encima de SMA50 (97.29).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 7.3%.
  - RSI 67: zona neutral.
**CSCO** (score 62, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (118.71) por encima de SMA50 (108.11).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 12.6%.
  - RSI 81: sobrecompra, riesgo de corrección.
  - Compra bloqueada por sobrecompra extrema (RSI 81 >= 80): se espera una corrección antes de entrar.
**ANET** (score 61, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (205.94) por encima de SMA50 (190.33).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 23.7%.
  - RSI 82: sobrecompra, riesgo de corrección.
  - Compra bloqueada por sobrecompra extrema (RSI 82 >= 80): se espera una corrección antes de entrar.
**CPAY** (score 61, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (457.33) por encima de SMA50 (440.96).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 7.8%.
  - RSI 53: zona neutral.
**CRWD** (score 61, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (246.81) por encima de SMA50 (239.25).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 11.5%.
  - RSI 58: zona neutral.
**PLTR** (score 61, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (188.76) por encima de SMA50 (180.71).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 15.1%.
  - RSI 75: sobrecompra, riesgo de corrección.
**APP** (score 60, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (447.15) por encima de SMA50 (375.64).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 11.2%.
  - RSI 85: sobrecompra, riesgo de corrección.
  - Compra bloqueada por sobrecompra extrema (RSI 85 >= 80): se espera una corrección antes de entrar.
**MPWR** (score 60, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (1391.07) por encima de SMA50 (1314.17).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 5.1%.
  - RSI 59: zona neutral.
**CVNA** (score 49, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (76.67) por encima de SMA50 (70.97).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 2.4%.
  - RSI 64: zona neutral.
**CRL** (score 42, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (344.95) por encima de SMA50 (340.90).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 10.5%.
  - RSI 63: zona neutral.
**TMO** (score 36, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (699.98) por encima de SMA50 (695.44).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 8.3%.
  - RSI 57: zona neutral.
**ALL** (score 27, señal HOLD)
  - Tendencia de corto plazo bajista: SMA20 (259.55) por debajo de SMA50 (259.80).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 5.1%.
  - RSI 45: zona neutral.
**MAR** (score 15, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (413.01) por encima de SMA50 (411.33).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -2.9%.
  - RSI 33: zona neutral.
**NCLH** (score 11, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (18.53) por encima de SMA50 (17.64).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -6.9%.
  - RSI 47: zona neutral.
**J** (score 2, señal HOLD)
  - Tendencia de corto plazo bajista: SMA20 (148.26) por debajo de SMA50 (150.15).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -1.7%.
  - RSI 38: zona neutral.
**DVA** (score -48, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (161.58) por debajo de SMA50 (171.59).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: 3.6%.
  - RSI 65: zona neutral.
**LVS** (score -48, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (36.44) por debajo de SMA50 (37.77).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -3.2%.
  - RSI 50: zona neutral.
**CRM** (score -49, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (169.22) por debajo de SMA50 (199.08).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -5.4%.
  - RSI 21: sobreventa, posible rebote.
**WSM** (score -50, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (185.20) por debajo de SMA50 (222.35).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -3.9%.
  - RSI 31: zona neutral.
**DECK** (score -51, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (76.94) por debajo de SMA50 (81.47).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -1.0%.
  - RSI 47: zona neutral.
**INTU** (score -51, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (276.82) por debajo de SMA50 (306.74).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: 0.9%.
  - RSI 56: zona neutral.
**NKE** (score -52, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (34.11) por debajo de SMA50 (35.89).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -1.4%.
  - RSI 47: zona neutral.
**TER** (score -53, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (232.07) por debajo de SMA50 (252.23).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -0.7%.
  - RSI 51: zona neutral.
**ADSK** (score -54, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (228.95) por debajo de SMA50 (243.45).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -5.5%.
  - RSI 30: sobreventa, posible rebote.
**AMAT** (score -55, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (315.11) por debajo de SMA50 (347.07).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -2.4%.
  - RSI 47: zona neutral.
**CDNS** (score -57, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (301.44) por debajo de SMA50 (312.02).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -7.7%.
  - RSI 45: zona neutral.
**NVR** (score -60, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (5249.45) por debajo de SMA50 (5656.64).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -9.0%.
  - RSI 21: sobreventa, posible rebote.
**LEN** (score -61, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (72.36) por debajo de SMA50 (79.62).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -15.6%.
  - RSI 19: sobreventa, posible rebote.
**EBAY** (score -62, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (103.64) por debajo de SMA50 (113.20).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -8.0%.
  - RSI 29: sobreventa, posible rebote.
**EXPE** (score -69, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (243.95) por debajo de SMA50 (258.68).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -9.1%.
  - RSI 36: zona neutral.

---
_Generado automáticamente el 2026-12-28T20:02:12.565Z. Fuente de datos: Yahoo Finance (público, retrasado). No constituye asesoría financiera._
## Análisis cualitativo de cierre (agente con búsqueda web)

No se encontró cobertura de prensa fechada el 2026-12-28 (cierre de S&P 500/Nasdaq, MSFT, XOM/CVX): el buscador devolvió sólo notas de días anteriores o de 2025. Para no inventar, no se atribuye el movimiento del día a ninguna causa. Último dato de contexto hallado: el 2026-12-23 el S&P 500 subió 0,8% a 7.378,44 y el Nasdaq 1,1% a 25.028,96 (ABC News/AP). En la cartera, el total combinado quedó prácticamente sin cambio vs. el cierre anterior.

### Core (largo plazo)
- **XOM / CVX:** la nota más reciente (2026-12-12) los describe con su peor día desde el "tariff crash", con CVX a ~15x ganancias vs ~16x de XOM. No es de hoy, pero coincide con la pérdida no realizada actual de ambos (XOM -9,2%, CVX -5,4%); el veredicto de research-notes (positivo, P/E futuro más bajo que el actual) no cambia.
- **JNJ:** research-notes marca un gatillo de venta activo (payout ratio > 100% haría insostenible el dividendo actual). Eso disparó la alerta por email de hoy. No se encontró noticia que lo confirme o desmienta.

### Satellite (técnico)
Sin noticias relevantes encontradas para las señales destacadas del día.

### Fuentes
- [How major US stock indexes fared Wednesday 12/23/2026](https://abcnews.com/Business/wireStory/major-us-stock-indexes-fared-wednesday-12232026-139154854)
- [Exxon and Chevron Stock Just Had Their Worst Day Since the Tariff Crash](https://247wallst.com/investing/2026/12/12/exxon-and-chevron-stock-just-had-their-worst-day-since-the-tariff-crash/)

⚠️ Este análisis cualitativo es generado por un agente con búsqueda web, no está validado por backtest, y sigue siendo parte de una simulación 100% educativa — no es asesoría financiera real.
