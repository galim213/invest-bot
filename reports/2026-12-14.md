# Reporte diario de inversión (simulado) — 2026-12-14

> ⚠️ **Simulación educativa con dinero ficticio.** No es asesoría financiera real ni una recomendación de inversión. No constituye asesoría financiera.

## Resumen combinado (core + satellite)

- Capital inicial total: $1000.00
- Valor total hoy: **$944.52**
- P&L acumulado: $-55.48 (-5.55%)
- Core (70%, largo plazo): $674.14 (-3.69%) | Satellite (30%, técnico): $270.38 (-9.87%)

**Régimen de mercado: BAJISTA** (benchmark vs su SMA200) — _solo informativo, no bloquea trades del satellite: lo probamos como filtro y empeoró el resultado fuera de muestra (ver validación multi-régimen)._

## Panorama de riesgo macro (contexto, no predicción)

- **VIX**: 23.63 — ELEVADO (Por encima del promedio histórico (~15-20).) Variación 10d: +4.4 pts.
- **Curva de rendimientos (10 años vs 3 meses)**: +0.60 pts — normal (sin inversión).
- **Spread de crédito (proxy HYG vs LQD, 20d)**: -2.26 pts — **ESTRÉS**.
- **Índice dólar (DXY)**: 105.93 (variación 10d: +1.21)

## 🏛️ Core — largo plazo, dividendos (70% del capital)

Comprado una sola vez, en partes iguales, en empresas de calidad con dividendo real. No se tradea con señales técnicas diarias — la lógica acá es "ser dueño y aguantar", no "adivinar el próximo movimiento".

| Ticker | Sector | Shares | Costo prom. | Precio actual | Valor total | % del sleeve | P&L no realizado | Último dividendo (de la empresa) | Cobrado este año | Cobrado desde el inicio |
|---|---|---|---|---|---|---|---|---|---|---|
| JNJ | Health Care | 0.270 | $259.61 | $259.60 | $70.00 | 10.4% | $-0.00 (-0.01%) | $1.3400/acción (2026-11-24) | $0.00 | $0.00 |
| PG | Consumer Staples | 0.442 | $158.20 | $173.12 | $76.60 | 11.4% | $6.60 (+9.43%) | $1.0890/acción (2026-10-23) | $0.00 | $0.00 |
| KO | Consumer Staples | 0.755 | $92.72 | $93.32 | $70.45 | 10.5% | $0.45 (+0.65%) | $0.5300/acción (2026-12-01) | $0.00 | $0.00 |
| XOM | Energy | 0.395 | $177.30 | $151.20 | $59.69 | 8.9% | $-10.31 (-14.72%) | $1.0700/acción (2026-11-16) | $0.00 | $0.00 |
| CVX | Energy | 0.311 | $224.78 | $196.63 | $61.23 | 9.1% | $-8.77 (-12.53%) | $1.7800/acción (2026-11-18) | $0.00 | $0.00 |
| JPM | Financials | 0.209 | $335.73 | $296.56 | $61.83 | 9.2% | $-8.17 (-11.67%) | $1.6500/acción (2026-10-06) | $0.00 | $0.00 |
| MSFT | Information Technology | 0.131 | $532.73 | $429.73 | $56.47 | 8.4% | $-13.53 (-19.33%) | $0.9800/acción (2026-11-19) | $0.00 | $0.00 |
| V | Financials | 0.172 | $406.96 | $430.42 | $74.04 | 11.0% | $4.04 (+5.77%) | $0.7800/acción (2026-11-10) | $0.00 | $0.00 |
| LMT | Industrials | 0.127 | $549.38 | $609.78 | $77.70 | 11.5% | $7.70 (+10.99%) | $3.6000/acción (2026-12-01) | $0.00 | $0.00 |
| TXN | Information Technology | 0.249 | $279.65 | $265.54 | $66.14 | 9.8% | $-3.51 (-5.05%) | $1.5200/acción (2026-10-30) | $0.00 | $0.00 |

**Dividendos acumulados desde el inicio: $0.00**

## 🛰️ Satellite — técnico, corto/mediano plazo (30% del capital)

El motor multi-factor sobre el S&P 500 completo (SMA, momentum, RSI). ⚠️ Esta porción **no tiene edge validado fuera de muestra** — ver `GRADUATION_CRITERIA.md`. Es la parte de aprendizaje/experimentación, con riesgo acotado al 30% del capital.

| Ticker | Sector | Shares | Costo prom. | Precio actual | Valor total | % del sleeve | P&L no realizado |
|---|---|---|---|---|---|---|---|
| TMO | Health Care | 0.114 | $690.08 | $674.55 | $77.21 | 28.6% | $-1.78 (-2.25%) |
| CRL | Health Care | 0.062 | $339.66 | $323.39 | $20.09 | 7.4% | $-1.01 (-4.79%) |
| MAR | Consumer Discretionary | 0.027 | $396.80 | $412.53 | $10.99 | 4.1% | $0.42 (+3.96%) |
| J | Industrials | 0.327 | $154.68 | $149.05 | $48.71 | 18.0% | $-1.84 (-3.64%) |
| ALL | Financials | 0.038 | $268.70 | $250.08 | $9.43 | 3.5% | $-0.70 (-6.93%) |
| CVNA | Consumer Discretionary | 0.566 | $76.03 | $78.62 | $44.52 | 16.5% | $1.47 (+3.41%) |
| NCLH | Consumer Discretionary | 1.385 | $18.98 | $18.49 | $25.61 | 9.5% | $-0.69 (-2.61%) |
| APP | Communication Services | 0.023 | $439.25 | $436.63 | $10.11 | 3.7% | $-0.06 (-0.60%) |
| HAS | Consumer Discretionary | 0.085 | $119.69 | $117.21 | $9.95 | 3.7% | $-0.21 (-2.08%) |

### Concentración y correlación (informativo)

- Posiciones: 9 · N efectivo por peso (1/HHI): **5.59**
- Correlación promedio entre posiciones (retornos diarios, últimas 60 ruedas): **0.20** → N efectivo ajustado por correlación: **2.89**
- Por sector: Health Care 38% · Consumer Discretionary 35% · Industrials 19% · Communication Services 4% · Financials 4%

_Solo mide el riesgo; no cambia decisiones. Un tope sectorial y otras formas de diversificar ya se probaron y empeoraron el resultado fuera de muestra (ver `GRADUATION_CRITERIA.md`)._

### Movimientos ejecutados hoy

_No se ejecutaron movimientos hoy._

### Señales destacadas (top 15 + posiciones abiertas, de 503 tickers evaluados)

| Ticker | Sector | Score | Señal | Precio | Motivo principal |
|---|---|---|---|---|---|
| BIIB | Health Care | 68 | BUY | $300.01 | Tendencia de corto plazo alcista: SMA20 (274.42) por encima de SMA50 (254.90). |
| CVNA | Consumer Discretionary | 67 | BUY | $78.62 | Tendencia de corto plazo alcista: SMA20 (71.84) por encima de SMA50 (67.81). |
| CHTR | Communication Services | 63 | BUY | $175.06 | Tendencia de corto plazo alcista: SMA20 (152.00) por encima de SMA50 (128.93). |
| TKO | Communication Services | 60 | HOLD | $219.40 | Tendencia de corto plazo alcista: SMA20 (199.05) por encima de SMA50 (188.74). |
| APP | Communication Services | 59 | BUY | $436.63 | Tendencia de corto plazo alcista: SMA20 (404.80) por encima de SMA50 (339.07). |
| NCLH | Consumer Discretionary | 59 | BUY | $18.49 | Tendencia de corto plazo alcista: SMA20 (17.99) por encima de SMA50 (17.08). |
| PANW | Information Technology | 58 | BUY | $430.98 | Tendencia de corto plazo alcista: SMA20 (396.32) por encima de SMA50 (377.64). |
| DPZ | Consumer Discretionary | 57 | BUY | $367.14 | Tendencia de corto plazo alcista: SMA20 (357.38) por encima de SMA50 (332.76). |
| GEN | Information Technology | 57 | BUY | $31.13 | Tendencia de corto plazo alcista: SMA20 (30.86) por encima de SMA50 (28.01). |
| REGN | Health Care | 57 | BUY | $1035.44 | Tendencia de corto plazo alcista: SMA20 (991.27) por encima de SMA50 (899.04). |
| CBOE | Financials | 53 | BUY | $368.70 | Tendencia de corto plazo alcista: SMA20 (367.01) por encima de SMA50 (341.59). |
| IBM | Information Technology | 52 | BUY | $271.16 | Tendencia de corto plazo alcista: SMA20 (253.15) por encima de SMA50 (245.54). |
| LH | Health Care | 52 | BUY | $376.51 | Tendencia de corto plazo alcista: SMA20 (375.01) por encima de SMA50 (353.38). |
| MCD | Consumer Discretionary | 52 | BUY | $287.92 | Tendencia de corto plazo alcista: SMA20 (278.67) por encima de SMA50 (262.69). |
| CMG | Consumer Discretionary | 51 | BUY | $38.03 | Tendencia de corto plazo alcista: SMA20 (37.71) por encima de SMA50 (34.09). |
| HAS | Consumer Discretionary | 43 | BUY | $117.21 | Tendencia de corto plazo alcista: SMA20 (114.71) por encima de SMA50 (111.47). |
| J | Industrials | 42 | BUY | $149.05 | Tendencia de corto plazo alcista: SMA20 (151.93) por encima de SMA50 (149.14). |
| MAR | Consumer Discretionary | 37 | BUY | $412.53 | Tendencia de corto plazo alcista: SMA20 (421.01) por encima de SMA50 (405.17). |
| ALL | Financials | 32 | HOLD | $250.08 | Tendencia de corto plazo alcista: SMA20 (264.82) por encima de SMA50 (255.07). |
| TMO | Health Care | 9 | HOLD | $674.55 | Tendencia de corto plazo alcista: SMA20 (689.44) por encima de SMA50 (687.89). |
| CRL | Health Care | 8 | HOLD | $323.39 | Tendencia de corto plazo alcista: SMA20 (338.44) por encima de SMA50 (333.05). |
| VRT | Industrials | -69 | SELL | $173.26 | Tendencia de corto plazo bajista: SMA20 (184.08) por debajo de SMA50 (204.36). |
| AMAT | Information Technology | -70 | SELL | $301.48 | Tendencia de corto plazo bajista: SMA20 (326.62) por debajo de SMA50 (380.59). |
| OXY | Energy | -70 | SELL | $49.29 | Tendencia de corto plazo bajista: SMA20 (53.84) por debajo de SMA50 (57.60). |
| DVN | Energy | -71 | SELL | $40.65 | Tendencia de corto plazo bajista: SMA20 (42.79) por debajo de SMA50 (46.08). |
| SMCI | Information Technology | -71 | SELL | $21.53 | Tendencia de corto plazo bajista: SMA20 (23.67) por debajo de SMA50 (29.94). |
| TWLO | Information Technology | -71 | SELL | $168.49 | Tendencia de corto plazo bajista: SMA20 (183.84) por debajo de SMA50 (221.36). |
| GOOGL | Communication Services | -72 | SELL | $268.18 | Tendencia de corto plazo bajista: SMA20 (280.91) por debajo de SMA50 (303.35). |
| GOOG | Communication Services | -72 | SELL | $264.29 | Tendencia de corto plazo bajista: SMA20 (277.80) por debajo de SMA50 (300.38). |
| BE | Industrials | -72 | SELL | $179.44 | Tendencia de corto plazo bajista: SMA20 (183.70) por debajo de SMA50 (208.65). |
| CIEN | Information Technology | -72 | SELL | $254.71 | Tendencia de corto plazo bajista: SMA20 (262.71) por debajo de SMA50 (308.35). |
| GEV | Industrials | -72 | SELL | $708.06 | Tendencia de corto plazo bajista: SMA20 (751.05) por debajo de SMA50 (835.56). |
| LRCX | Information Technology | -72 | SELL | $177.22 | Tendencia de corto plazo bajista: SMA20 (196.02) por debajo de SMA50 (233.65). |
| BA | Industrials | -73 | SELL | $153.40 | Tendencia de corto plazo bajista: SMA20 (164.47) por debajo de SMA50 (174.62). |
| ON | Information Technology | -73 | SELL | $62.15 | Tendencia de corto plazo bajista: SMA20 (65.65) por debajo de SMA50 (70.81). |
| INTC | Information Technology | -74 | SELL | $52.90 | Tendencia de corto plazo bajista: SMA20 (56.59) por debajo de SMA50 (72.96). |

#### Detalle de razonamiento (señales destacadas)

**BIIB** (score 68, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (274.42) por encima de SMA50 (254.90).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 15.0%.
  - RSI 70: sobrecompra, riesgo de corrección.
**CVNA** (score 67, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (71.84) por encima de SMA50 (67.81).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 10.7%.
  - RSI 72: sobrecompra, riesgo de corrección.
**CHTR** (score 63, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (152.00) por encima de SMA50 (128.93).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 16.5%.
  - RSI 79: sobrecompra, riesgo de corrección.
**TKO** (score 60, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (199.05) por encima de SMA50 (188.74).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 11.0%.
  - RSI 89: sobrecompra, riesgo de corrección.
  - Compra bloqueada por sobrecompra extrema (RSI 89 >= 80): se espera una corrección antes de entrar.
**APP** (score 59, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (404.80) por encima de SMA50 (339.07).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 6.8%.
  - RSI 68: zona neutral.
**NCLH** (score 59, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (17.99) por encima de SMA50 (17.08).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 5.5%.
  - RSI 63: zona neutral.
**PANW** (score 58, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (396.32) por encima de SMA50 (377.64).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 6.7%.
  - RSI 70: zona neutral.
**DPZ** (score 57, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (357.38) por encima de SMA50 (332.76).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 4.9%.
  - RSI 63: zona neutral.
**GEN** (score 57, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (30.86) por encima de SMA50 (28.01).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 3.8%.
  - RSI 57: zona neutral.
**REGN** (score 57, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (991.27) por encima de SMA50 (899.04).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 6.8%.
  - RSI 72: sobrecompra, riesgo de corrección.
**CBOE** (score 53, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (367.01) por encima de SMA50 (341.59).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 2.8%.
  - RSI 59: zona neutral.
**IBM** (score 52, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (253.15) por encima de SMA50 (245.54).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 10.6%.
  - RSI 72: sobrecompra, riesgo de corrección.
**LH** (score 52, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (375.01) por encima de SMA50 (353.38).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 1.6%.
  - RSI 55: zona neutral.
**MCD** (score 52, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (278.67) por encima de SMA50 (262.69).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 4.1%.
  - RSI 68: zona neutral.
**CMG** (score 51, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (37.71) por encima de SMA50 (34.09).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 2.2%.
  - RSI 58: zona neutral.
**HAS** (score 43, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (114.71) por encima de SMA50 (111.47).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 4.6%.
  - RSI 57: zona neutral.
**J** (score 42, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (151.93) por encima de SMA50 (149.14).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 3.3%.
  - RSI 39: zona neutral.
**MAR** (score 37, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (421.01) por encima de SMA50 (405.17).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -2.0%.
  - RSI 47: zona neutral.
**ALL** (score 32, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (264.82) por encima de SMA50 (255.07).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -6.0%.
  - RSI 35: zona neutral.
**TMO** (score 9, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (689.44) por encima de SMA50 (687.89).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -1.9%.
  - RSI 45: zona neutral.
**CRL** (score 8, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (338.44) por encima de SMA50 (333.05).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -6.7%.
  - RSI 41: zona neutral.
**VRT** (score -69, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (184.08) por debajo de SMA50 (204.36).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -7.7%.
  - RSI 44: zona neutral.
**AMAT** (score -70, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (326.62) por debajo de SMA50 (380.59).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -9.1%.
  - RSI 38: zona neutral.
**OXY** (score -70, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (53.84) por debajo de SMA50 (57.60).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -10.1%.
  - RSI 34: zona neutral.
**DVN** (score -71, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (42.79) por debajo de SMA50 (46.08).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -7.5%.
  - RSI 48: zona neutral.
**SMCI** (score -71, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (23.67) por debajo de SMA50 (29.94).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -9.5%.
  - RSI 38: zona neutral.
**TWLO** (score -71, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (183.84) por debajo de SMA50 (221.36).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -10.1%.
  - RSI 35: zona neutral.
**GOOGL** (score -72, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (280.91) por debajo de SMA50 (303.35).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -9.1%.
  - RSI 41: zona neutral.
**GOOG** (score -72, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (277.80) por debajo de SMA50 (300.38).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -9.3%.
  - RSI 39: zona neutral.
**BE** (score -72, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (183.70) por debajo de SMA50 (208.65).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -6.7%.
  - RSI 54: zona neutral.
**CIEN** (score -72, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (262.71) por debajo de SMA50 (308.35).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -7.8%.
  - RSI 47: zona neutral.
**GEV** (score -72, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (751.05) por debajo de SMA50 (835.56).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -8.8%.
  - RSI 43: zona neutral.
**LRCX** (score -72, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (196.02) por debajo de SMA50 (233.65).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -10.4%.
  - RSI 36: zona neutral.
**BA** (score -73, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (164.47) por debajo de SMA50 (174.62).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -10.3%.
  - RSI 38: zona neutral.
**ON** (score -73, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (65.65) por debajo de SMA50 (70.81).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -9.0%.
  - RSI 44: zona neutral.
**INTC** (score -74, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (56.59) por debajo de SMA50 (72.96).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -10.6%.
  - RSI 40: zona neutral.

---
_Generado automáticamente el 2026-12-14T20:06:54.928Z. Fuente de datos: Yahoo Finance (público, retrasado). No constituye asesoría financiera._
## Análisis cualitativo de cierre (agente con búsqueda web)

No se encontró cobertura periodística fechada del 2026-12-14 (cierre de S&P 500/Nasdaq ni noticias específicas de los tickers del core o del satellite). Lo más cercano encontrado: el viernes 11 de diciembre los índices rebotaron parcialmente tras una fuerte caída el jueves, en la que fue la segunda semana consecutiva a la baja para el Dow y el S&P 500 y la segunda peor semana de 2026. Eso es coherente con el régimen BAJISTA, el VIX elevado (23.6) y el estrés en spreads de crédito que ya muestra el reporte, pero no explica el movimiento puntual de hoy.

### Core (largo plazo)
Sin noticia relevante fechada hoy para ningún ticker del core; no se contradice ni refuerza el veredicto de research-notes-latest.md. Nota: JNJ tiene un gatillo de venta activo en research notes (payout ratio por encima del 100% haría insostenible el dividendo); se envió alerta por email.

### Satellite (técnico)
Sin noticia relevante fechada hoy para BIIB, CVNA, CHTR, APP, NCLH u otros de las señales destacadas.

### Fuentes
- [S&P 500, Nasdaq y Dow: resúmenes de cierre (búsqueda general)](https://www.nasdaq.com/articles/stocks-settle-lower-weakness-big-tech-weighs)
- [How major US stock indexes fared (La Nación)](https://www.lanacion.com.ar/usa/how-major-us-stock-indexes-fared-monday-1272026-nid07122026/)

⚠️ Este análisis cualitativo es generado por un agente con búsqueda web, no está validado por backtest, y sigue siendo parte de una simulación 100% educativa — no es asesoría financiera real.
