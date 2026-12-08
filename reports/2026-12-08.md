# Reporte diario de inversión (simulado) — 2026-12-08

> ⚠️ **Simulación educativa con dinero ficticio.** No es asesoría financiera real ni una recomendación de inversión. No constituye asesoría financiera.

## Resumen combinado (core + satellite)

- Capital inicial total: $1000.00
- Valor total hoy: **$987.72**
- P&L acumulado: $-12.28 (-1.23%)
- Core (70%, largo plazo): $705.53 (+0.79%) | Satellite (30%, técnico): $282.18 (-5.94%)

**Régimen de mercado: BAJISTA** (benchmark vs su SMA200) — _solo informativo, no bloquea trades del satellite: lo probamos como filtro y empeoró el resultado fuera de muestra (ver validación multi-régimen)._

## Panorama de riesgo macro (contexto, no predicción)

- **VIX**: 21.82 — ELEVADO (Por encima del promedio histórico (~15-20).) Variación 10d: -6.5 pts.
- **Curva de rendimientos (10 años vs 3 meses)**: +0.75 pts — normal (sin inversión).
- **Spread de crédito (proxy HYG vs LQD, 20d)**: -0.39 pts — normal.
- **Índice dólar (DXY)**: 104.73 (variación 10d: +0.92)

## 🏛️ Core — largo plazo, dividendos (70% del capital)

Comprado una sola vez, en partes iguales, en empresas de calidad con dividendo real. No se tradea con señales técnicas diarias — la lógica acá es "ser dueño y aguantar", no "adivinar el próximo movimiento".

| Ticker | Sector | Shares | Costo prom. | Precio actual | Valor total | % del sleeve | P&L no realizado | Último dividendo (de la empresa) | Cobrado este año | Cobrado desde el inicio |
|---|---|---|---|---|---|---|---|---|---|---|
| JNJ | Health Care | 0.270 | $259.61 | $268.71 | $72.45 | 10.3% | $2.45 (+3.50%) | $1.3400/acción (2026-11-24) | $0.00 | $0.00 |
| PG | Consumer Staples | 0.442 | $158.20 | $176.98 | $78.31 | 11.1% | $8.31 (+11.87%) | $1.0890/acción (2026-10-23) | $0.00 | $0.00 |
| KO | Consumer Staples | 0.755 | $92.72 | $96.69 | $73.00 | 10.3% | $3.00 (+4.28%) | $0.5300/acción (2026-12-01) | $0.00 | $0.00 |
| XOM | Energy | 0.395 | $177.30 | $163.02 | $64.36 | 9.1% | $-5.64 (-8.06%) | $1.0700/acción (2026-11-16) | $0.00 | $0.00 |
| CVX | Energy | 0.311 | $224.78 | $212.99 | $66.33 | 9.4% | $-3.67 (-5.25%) | $1.7800/acción (2026-11-18) | $0.00 | $0.00 |
| JPM | Financials | 0.209 | $335.73 | $311.52 | $64.95 | 9.2% | $-5.05 (-7.21%) | $1.6500/acción (2026-10-06) | $0.00 | $0.00 |
| MSFT | Information Technology | 0.131 | $532.73 | $477.37 | $62.73 | 8.9% | $-7.27 (-10.39%) | $0.9800/acción (2026-11-19) | $0.00 | $0.00 |
| V | Financials | 0.172 | $406.96 | $437.30 | $75.22 | 10.7% | $5.22 (+7.46%) | $0.7800/acción (2026-11-10) | $0.00 | $0.00 |
| LMT | Industrials | 0.127 | $549.38 | $622.21 | $79.28 | 11.2% | $9.28 (+13.26%) | $3.6000/acción (2026-12-01) | $0.00 | $0.00 |
| TXN | Information Technology | 0.249 | $279.65 | $276.68 | $68.91 | 9.8% | $-0.74 (-1.06%) | $1.5200/acción (2026-10-30) | $0.00 | $0.00 |

**Dividendos acumulados desde el inicio: $0.00**

## 🛰️ Satellite — técnico, corto/mediano plazo (30% del capital)

El motor multi-factor sobre el S&P 500 completo (SMA, momentum, RSI). ⚠️ Esta porción **no tiene edge validado fuera de muestra** — ver `GRADUATION_CRITERIA.md`. Es la parte de aprendizaje/experimentación, con riesgo acotado al 30% del capital.

| Ticker | Sector | Shares | Costo prom. | Precio actual | Valor total | % del sleeve | P&L no realizado |
|---|---|---|---|---|---|---|---|
| ISRG | Health Care | 0.221 | $438.48 | $423.84 | $93.80 | 33.2% | $-3.24 (-3.34%) |
| TMO | Health Care | 0.114 | $690.08 | $716.74 | $82.04 | 29.1% | $3.05 (+3.86%) |
| CRL | Health Care | 0.062 | $339.66 | $342.20 | $21.26 | 7.5% | $0.16 (+0.75%) |
| MAR | Consumer Discretionary | 0.027 | $396.80 | $431.77 | $11.50 | 4.1% | $0.93 (+8.81%) |
| J | Industrials | 0.327 | $154.68 | $153.32 | $50.10 | 17.8% | $-0.44 (-0.88%) |
| ALL | Financials | 0.038 | $268.70 | $265.52 | $10.02 | 3.5% | $-0.12 (-1.18%) |

### Concentración y correlación (informativo)

- Posiciones: 6 · N efectivo por peso (1/HHI): **3.86**
- Correlación promedio entre posiciones (retornos diarios, últimas 60 ruedas): **0.16** → N efectivo ajustado por correlación: **2.66**
- Por sector: Health Care 73% · Industrials 19% · Consumer Discretionary 4% · Financials 4%

_Solo mide el riesgo; no cambia decisiones. Un tope sectorial y otras formas de diversificar ya se probaron y empeoraron el resultado fuera de muestra (ver `GRADUATION_CRITERIA.md`)._

### Movimientos ejecutados hoy

_No se ejecutaron movimientos hoy._

### Señales destacadas (top 15 + posiciones abiertas, de 503 tickers evaluados)

| Ticker | Sector | Score | Señal | Precio | Motivo principal |
|---|---|---|---|---|---|
| APP | Communication Services | 76 | BUY | $425.45 | Tendencia de corto plazo alcista: SMA20 (396.53) por encima de SMA50 (326.61). |
| CVNA | Consumer Discretionary | 74 | BUY | $77.04 | Tendencia de corto plazo alcista: SMA20 (70.98) por encima de SMA50 (66.72). |
| CMCSA | Communication Services | 71 | BUY | $27.13 | Tendencia de corto plazo alcista: SMA20 (25.27) por encima de SMA50 (23.43). |
| CBOE | Financials | 70 | BUY | $385.48 | Tendencia de corto plazo alcista: SMA20 (365.56) por encima de SMA50 (333.17). |
| NCLH | Consumer Discretionary | 69 | BUY | $18.22 | Tendencia de corto plazo alcista: SMA20 (17.90) por encima de SMA50 (16.75). |
| CLX | Consumer Staples | 68 | BUY | $113.73 | Tendencia de corto plazo alcista: SMA20 (109.10) por encima de SMA50 (95.62). |
| BIIB | Health Care | 67 | BUY | $303.76 | Tendencia de corto plazo alcista: SMA20 (264.86) por encima de SMA50 (248.78). |
| CDW | Information Technology | 67 | BUY | $184.51 | Tendencia de corto plazo alcista: SMA20 (172.24) por encima de SMA50 (158.86). |
| REGN | Health Care | 67 | BUY | $1059.08 | Tendencia de corto plazo alcista: SMA20 (971.90) por encima de SMA50 (875.25). |
| STZ | Consumer Staples | 66 | BUY | $146.55 | Tendencia de corto plazo alcista: SMA20 (143.27) por encima de SMA50 (134.42). |
| DLTR | Consumer Staples | 66 | BUY | $149.50 | Tendencia de corto plazo alcista: SMA20 (144.76) por encima de SMA50 (132.68). |
| GEN | Information Technology | 66 | BUY | $32.78 | Tendencia de corto plazo alcista: SMA20 (30.52) por encima de SMA50 (27.21). |
| TTWO | Communication Services | 66 | BUY | $238.72 | Tendencia de corto plazo alcista: SMA20 (225.09) por encima de SMA50 (212.41). |
| CHTR | Communication Services | 65 | BUY | $176.78 | Tendencia de corto plazo alcista: SMA20 (143.62) por encima de SMA50 (123.59). |
| OMC | Communication Services | 65 | BUY | $95.27 | Tendencia de corto plazo alcista: SMA20 (89.86) por encima de SMA50 (83.77). |
| MAR | Consumer Discretionary | 57 | BUY | $431.77 | Tendencia de corto plazo alcista: SMA20 (422.21) por encima de SMA50 (400.17). |
| ALL | Financials | 55 | BUY | $265.52 | Tendencia de corto plazo alcista: SMA20 (266.10) por encima de SMA50 (252.35). |
| CRL | Health Care | 37 | BUY | $342.20 | Tendencia de corto plazo alcista: SMA20 (340.88) por encima de SMA50 (330.04). |
| J | Industrials | 35 | BUY | $153.32 | Tendencia de corto plazo alcista: SMA20 (153.46) por encima de SMA50 (148.12). |
| TMO | Health Care | 26 | HOLD | $716.74 | Tendencia de corto plazo alcista: SMA20 (695.54) por encima de SMA50 (686.86). |
| ISRG | Health Care | -8 | HOLD | $423.84 | Tendencia de corto plazo bajista: SMA20 (426.81) por debajo de SMA50 (429.95). |
| MCHP | Information Technology | -62 | SELL | $58.72 | Tendencia de corto plazo bajista: SMA20 (60.29) por debajo de SMA50 (68.94). |
| TER | Information Technology | -62 | SELL | $222.44 | Tendencia de corto plazo bajista: SMA20 (234.97) por debajo de SMA50 (297.03). |
| VRT | Industrials | -62 | SELL | $176.83 | Tendencia de corto plazo bajista: SMA20 (189.52) por debajo de SMA50 (210.05). |
| MU | Information Technology | -64 | SELL | $669.25 | Tendencia de corto plazo bajista: SMA20 (704.88) por debajo de SMA50 (839.48). |
| FLEX | Information Technology | -65 | SELL | $69.67 | Tendencia de corto plazo bajista: SMA20 (73.86) por debajo de SMA50 (87.03). |
| AMD | Information Technology | -66 | SELL | $418.45 | Tendencia de corto plazo bajista: SMA20 (473.71) por debajo de SMA50 (523.07). |
| ON | Information Technology | -67 | SELL | $62.01 | Tendencia de corto plazo bajista: SMA20 (67.44) por debajo de SMA50 (72.12). |
| COIN | Financials | -69 | SELL | $99.50 | Tendencia de corto plazo bajista: SMA20 (110.66) por debajo de SMA50 (144.75). |
| ORCL | Information Technology | -71 | SELL | $96.72 | Tendencia de corto plazo bajista: SMA20 (110.82) por debajo de SMA50 (123.65). |
| AMAT | Information Technology | -72 | SELL | $316.77 | Tendencia de corto plazo bajista: SMA20 (340.77) por debajo de SMA50 (397.71). |
| INTC | Information Technology | -73 | SELL | $55.12 | Tendencia de corto plazo bajista: SMA20 (57.73) por debajo de SMA50 (78.09). |
| SMCI | Information Technology | -73 | SELL | $22.31 | Tendencia de corto plazo bajista: SMA20 (24.81) por debajo de SMA50 (31.51). |
| NVDA | Information Technology | -74 | SELL | $130.77 | Tendencia de corto plazo bajista: SMA20 (151.71) por debajo de SMA50 (190.58). |
| ADI | Information Technology | -75 | SELL | $338.58 | Tendencia de corto plazo bajista: SMA20 (364.87) por debajo de SMA50 (388.12). |
| LRCX | Information Technology | -75 | SELL | $189.18 | Tendencia de corto plazo bajista: SMA20 (205.41) por debajo de SMA50 (245.83). |

#### Detalle de razonamiento (señales destacadas)

**APP** (score 76, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (396.53) por encima de SMA50 (326.61).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 13.8%.
  - RSI 56: zona neutral.
**CVNA** (score 74, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (70.98) por encima de SMA50 (66.72).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 13.6%.
  - RSI 60: zona neutral.
**CMCSA** (score 71, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (25.27) por encima de SMA50 (23.43).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 9.7%.
  - RSI 64: zona neutral.
**CBOE** (score 70, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (365.56) por encima de SMA50 (333.17).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 9.0%.
  - RSI 62: zona neutral.
**NCLH** (score 69, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (17.90) por encima de SMA50 (16.75).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 7.2%.
  - RSI 54: zona neutral.
**CLX** (score 68, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (109.10) por encima de SMA50 (95.62).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 9.2%.
  - RSI 67: zona neutral.
**BIIB** (score 67, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (264.86) por encima de SMA50 (248.78).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 18.3%.
  - RSI 72: sobrecompra, riesgo de corrección.
**CDW** (score 67, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (172.24) por encima de SMA50 (158.86).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 8.9%.
  - RSI 67: zona neutral.
**REGN** (score 67, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (971.90) por encima de SMA50 (875.25).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 12.4%.
  - RSI 72: sobrecompra, riesgo de corrección.
**STZ** (score 66, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (143.27) por encima de SMA50 (134.42).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 6.3%.
  - RSI 56: zona neutral.
**DLTR** (score 66, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (144.76) por encima de SMA50 (132.68).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 7.5%.
  - RSI 60: zona neutral.
**GEN** (score 66, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (30.52) por encima de SMA50 (27.21).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 9.1%.
  - RSI 69: zona neutral.
**TTWO** (score 66, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (225.09) por encima de SMA50 (212.41).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 14.0%.
  - RSI 73: sobrecompra, riesgo de corrección.
**CHTR** (score 65, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (143.62) por encima de SMA50 (123.59).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 38.2%.
  - RSI 74: sobrecompra, riesgo de corrección.
**OMC** (score 65, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (89.86) por encima de SMA50 (83.77).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 9.1%.
  - RSI 71: sobrecompra, riesgo de corrección.
**MAR** (score 57, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (422.21) por encima de SMA50 (400.17).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 3.9%.
  - RSI 59: zona neutral.
**ALL** (score 55, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (266.10) por encima de SMA50 (252.35).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 0.5%.
  - RSI 45: zona neutral.
**CRL** (score 37, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (340.88) por encima de SMA50 (330.04).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 1.2%.
  - RSI 54: zona neutral.
**J** (score 35, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (153.46) por encima de SMA50 (148.12).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -2.4%.
  - RSI 45: zona neutral.
**TMO** (score 26, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (695.54) por encima de SMA50 (686.86).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 4.2%.
  - RSI 61: zona neutral.
**ISRG** (score -8, señal HOLD)
  - Tendencia de corto plazo bajista: SMA20 (426.81) por debajo de SMA50 (429.95).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: 1.8%.
  - RSI 47: zona neutral.
**MCHP** (score -62, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (60.29) por debajo de SMA50 (68.94).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -4.1%.
  - RSI 50: zona neutral.
**TER** (score -62, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (234.97) por debajo de SMA50 (297.03).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -4.7%.
  - RSI 47: zona neutral.
**VRT** (score -62, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (189.52) por debajo de SMA50 (210.05).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -5.1%.
  - RSI 45: zona neutral.
**MU** (score -64, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (704.88) por debajo de SMA50 (839.48).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -5.4%.
  - RSI 46: zona neutral.
**FLEX** (score -65, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (73.86) por debajo de SMA50 (87.03).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -5.8%.
  - RSI 47: zona neutral.
**AMD** (score -66, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (473.71) por debajo de SMA50 (523.07).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -7.7%.
  - RSI 39: zona neutral.
**ON** (score -67, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (67.44) por debajo de SMA50 (72.12).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -7.1%.
  - RSI 43: zona neutral.
**COIN** (score -69, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (110.66) por debajo de SMA50 (144.75).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -8.5%.
  - RSI 38: zona neutral.
**ORCL** (score -71, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (110.82) por debajo de SMA50 (123.65).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -14.9%.
  - RSI 35: zona neutral.
**AMAT** (score -72, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (340.77) por debajo de SMA50 (397.71).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -8.7%.
  - RSI 43: zona neutral.
**INTC** (score -73, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (57.73) por debajo de SMA50 (78.09).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -7.6%.
  - RSI 50: zona neutral.
**SMCI** (score -73, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (24.81) por debajo de SMA50 (31.51).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -9.1%.
  - RSI 44: zona neutral.
**NVDA** (score -74, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (151.71) por debajo de SMA50 (190.58).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -20.6%.
  - RSI 40: zona neutral.
**ADI** (score -75, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (364.87) por debajo de SMA50 (388.12).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -10.3%.
  - RSI 41: zona neutral.
**LRCX** (score -75, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (205.41) por debajo de SMA50 (245.83).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -9.7%.
  - RSI 43: zona neutral.

---
_Generado automáticamente el 2026-12-08T20:06:51.155Z. Fuente de datos: Yahoo Finance (público, retrasado). No constituye asesoría financiera._
## Análisis cualitativo de cierre (agente con búsqueda web)

No se encontraron noticias financieras fechadas el 2026-12-08: las búsquedas web (cierre de S&P 500/Nasdaq, MSFT, XOM/CVX) devolvieron solo artículos de meses anteriores o sin fecha confiable, por lo que no se atribuye ningún movimiento de hoy a una noticia concreta. Contexto del bot: régimen BAJISTA (SPY bajo SMA200), VIX 21.82, core +0.79% y satellite +2.2% en el día (total $987.72).

Alerta activa del día: JNJ (core) tiene un gatillo de venta en research-notes (payout ratio > 100% haría insostenible el dividendo); se envió email de alerta.

### Core (largo plazo)
Sin noticia relevante verificada de hoy.

### Satellite (técnico)
Sin noticia relevante verificada de hoy.

### Fuentes
- [Stock Market Today, June 2 (Nasdaq)](https://nasdaq.com/articles/stock-market-today-june-2-chipmakers-drive-sp-500-another-record-close) — solo contexto histórico, no de hoy
- [Microsoft Corporation (MSFT) - StockAnalysis](https://stockanalysis.com/stocks/MSFT/) — consenso de analistas, no de hoy

⚠️ Este análisis cualitativo es generado por un agente con búsqueda web, no está validado por backtest, y sigue siendo parte de una simulación 100% educativa — no es asesoría financiera real.
