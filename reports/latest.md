# Reporte diario de inversión (simulado) — 2026-12-10

> ⚠️ **Simulación educativa con dinero ficticio.** No es asesoría financiera real ni una recomendación de inversión. No constituye asesoría financiera.

## Resumen combinado (core + satellite)

- Capital inicial total: $1000.00
- Valor total hoy: **$958.39**
- P&L acumulado: $-41.61 (-4.16%)
- Core (70%, largo plazo): $688.91 (-1.58%) | Satellite (30%, técnico): $269.48 (-10.17%)

**Régimen de mercado: BAJISTA** (benchmark vs su SMA200) — _solo informativo, no bloquea trades del satellite: lo probamos como filtro y empeoró el resultado fuera de muestra (ver validación multi-régimen)._

## Panorama de riesgo macro (contexto, no predicción)

- **VIX**: 25.46 — ELEVADO (Por encima del promedio histórico (~15-20).) Variación 10d: +1.6 pts.
- **Curva de rendimientos (10 años vs 3 meses)**: +0.69 pts — normal (sin inversión).
- **Spread de crédito (proxy HYG vs LQD, 20d)**: -1.38 pts — normal.
- **Índice dólar (DXY)**: 105.70 (variación 10d: +1.69)

## 🏛️ Core — largo plazo, dividendos (70% del capital)

Comprado una sola vez, en partes iguales, en empresas de calidad con dividendo real. No se tradea con señales técnicas diarias — la lógica acá es "ser dueño y aguantar", no "adivinar el próximo movimiento".

| Ticker | Sector | Shares | Costo prom. | Precio actual | Valor total | % del sleeve | P&L no realizado | Último dividendo (de la empresa) | Cobrado este año | Cobrado desde el inicio |
|---|---|---|---|---|---|---|---|---|---|---|
| JNJ | Health Care | 0.270 | $259.61 | $258.36 | $69.66 | 10.1% | $-0.34 (-0.48%) | $1.3400/acción (2026-11-24) | $0.00 | $0.00 |
| PG | Consumer Staples | 0.442 | $158.20 | $173.70 | $76.86 | 11.2% | $6.86 (+9.80%) | $1.0890/acción (2026-10-23) | $0.00 | $0.00 |
| KO | Consumer Staples | 0.755 | $92.72 | $94.58 | $71.40 | 10.4% | $1.40 (+2.00%) | $0.5300/acción (2026-12-01) | $0.00 | $0.00 |
| XOM | Energy | 0.395 | $177.30 | $160.73 | $63.45 | 9.2% | $-6.55 (-9.35%) | $1.0700/acción (2026-11-16) | $0.00 | $0.00 |
| CVX | Energy | 0.311 | $224.78 | $210.18 | $65.45 | 9.5% | $-4.55 (-6.50%) | $1.7800/acción (2026-11-18) | $0.00 | $0.00 |
| JPM | Financials | 0.209 | $335.73 | $304.50 | $63.49 | 9.2% | $-6.51 (-9.30%) | $1.6500/acción (2026-10-06) | $0.00 | $0.00 |
| MSFT | Information Technology | 0.131 | $532.73 | $441.73 | $58.04 | 8.4% | $-11.96 (-17.08%) | $0.9800/acción (2026-11-19) | $0.00 | $0.00 |
| V | Financials | 0.172 | $406.96 | $429.55 | $73.89 | 10.7% | $3.89 (+5.55%) | $0.7800/acción (2026-11-10) | $0.00 | $0.00 |
| LMT | Industrials | 0.127 | $549.38 | $621.67 | $79.21 | 11.5% | $9.21 (+13.16%) | $3.6000/acción (2026-12-01) | $0.00 | $0.00 |
| TXN | Information Technology | 0.249 | $279.65 | $270.82 | $67.45 | 9.8% | $-2.20 (-3.16%) | $1.5200/acción (2026-10-30) | $0.00 | $0.00 |

**Dividendos acumulados desde el inicio: $0.00**

## 🛰️ Satellite — técnico, corto/mediano plazo (30% del capital)

El motor multi-factor sobre el S&P 500 completo (SMA, momentum, RSI). ⚠️ Esta porción **no tiene edge validado fuera de muestra** — ver `GRADUATION_CRITERIA.md`. Es la parte de aprendizaje/experimentación, con riesgo acotado al 30% del capital.

| Ticker | Sector | Shares | Costo prom. | Precio actual | Valor total | % del sleeve | P&L no realizado |
|---|---|---|---|---|---|---|---|
| TMO | Health Care | 0.114 | $690.08 | $673.47 | $77.08 | 28.6% | $-1.90 (-2.41%) |
| CRL | Health Care | 0.062 | $339.66 | $327.07 | $20.32 | 7.5% | $-0.78 (-3.71%) |
| MAR | Consumer Discretionary | 0.027 | $396.80 | $421.24 | $11.22 | 4.2% | $0.65 (+6.16%) |
| J | Industrials | 0.327 | $154.68 | $150.32 | $49.12 | 18.2% | $-1.42 (-2.82%) |
| ALL | Financials | 0.038 | $268.70 | $260.78 | $9.84 | 3.7% | $-0.30 (-2.95%) |
| CVNA | Consumer Discretionary | 0.566 | $76.03 | $73.93 | $41.86 | 15.5% | $-1.19 (-2.77%) |
| NCLH | Consumer Discretionary | 1.385 | $18.98 | $18.86 | $26.13 | 9.7% | $-0.16 (-0.61%) |
| APP | Communication Services | 0.023 | $439.25 | $438.61 | $10.16 | 3.8% | $-0.01 (-0.15%) |
| HAS | Consumer Discretionary | 0.085 | $119.69 | $117.63 | $9.99 | 3.7% | $-0.18 (-1.73%) |

### Concentración y correlación (informativo)

- Posiciones: 9 · N efectivo por peso (1/HHI): **5.62**
- Correlación promedio entre posiciones (retornos diarios, últimas 60 ruedas): **0.20** → N efectivo ajustado por correlación: **2.90**
- Por sector: Health Care 38% · Consumer Discretionary 35% · Industrials 19% · Communication Services 4% · Financials 4%

_Solo mide el riesgo; no cambia decisiones. Un tope sectorial y otras formas de diversificar ya se probaron y empeoraron el resultado fuera de muestra (ver `GRADUATION_CRITERIA.md`)._

### Movimientos ejecutados hoy

_No se ejecutaron movimientos hoy._

### Señales destacadas (top 15 + posiciones abiertas, de 503 tickers evaluados)

| Ticker | Sector | Score | Señal | Precio | Motivo principal |
|---|---|---|---|---|---|
| NCLH | Consumer Discretionary | 72 | BUY | $18.86 | Tendencia de corto plazo alcista: SMA20 (17.92) por encima de SMA50 (16.92). |
| APP | Communication Services | 71 | BUY | $438.61 | Tendencia de corto plazo alcista: SMA20 (400.69) por encima de SMA50 (332.36). |
| CVNA | Consumer Discretionary | 71 | BUY | $73.93 | Tendencia de corto plazo alcista: SMA20 (71.15) por encima de SMA50 (67.20). |
| BIIB | Health Care | 67 | BUY | $299.17 | Tendencia de corto plazo alcista: SMA20 (269.41) por encima de SMA50 (251.67). |
| CHTR | Communication Services | 65 | BUY | $175.59 | Tendencia de corto plazo alcista: SMA20 (148.06) por encima de SMA50 (126.34). |
| CBOE | Financials | 64 | BUY | $377.47 | Tendencia de corto plazo alcista: SMA20 (367.17) por encima de SMA50 (337.75). |
| GEN | Information Technology | 62 | BUY | $32.03 | Tendencia de corto plazo alcista: SMA20 (30.74) por encima de SMA50 (27.65). |
| HAS | Consumer Discretionary | 59 | BUY | $117.63 | Tendencia de corto plazo alcista: SMA20 (114.95) por encima de SMA50 (110.32). |
| TKO | Communication Services | 59 | HOLD | $209.59 | Tendencia de corto plazo alcista: SMA20 (196.89) por encima de SMA50 (187.12). |
| CMG | Consumer Discretionary | 56 | BUY | $39.40 | Tendencia de corto plazo alcista: SMA20 (37.33) por encima de SMA50 (33.82). |
| STZ | Consumer Staples | 54 | BUY | $142.65 | Tendencia de corto plazo alcista: SMA20 (143.15) por encima de SMA50 (135.69). |
| NDAQ | Financials | 54 | BUY | $113.33 | Tendencia de corto plazo alcista: SMA20 (109.04) por encima de SMA50 (103.36). |
| VRSK | Industrials | 53 | BUY | $212.43 | Tendencia de corto plazo alcista: SMA20 (204.66) por encima de SMA50 (194.88). |
| LH | Health Care | 52 | BUY | $375.84 | Tendencia de corto plazo alcista: SMA20 (374.24) por encima de SMA50 (350.48). |
| RCL | Consumer Discretionary | 52 | BUY | $327.80 | Tendencia de corto plazo alcista: SMA20 (320.49) por encima de SMA50 (306.09). |
| MAR | Consumer Discretionary | 48 | BUY | $421.24 | Tendencia de corto plazo alcista: SMA20 (421.81) por encima de SMA50 (402.81). |
| J | Industrials | 46 | BUY | $150.32 | Tendencia de corto plazo alcista: SMA20 (152.86) por encima de SMA50 (148.73). |
| ALL | Financials | 42 | BUY | $260.78 | Tendencia de corto plazo alcista: SMA20 (266.39) por encima de SMA50 (253.98). |
| CRL | Health Care | 26 | HOLD | $327.07 | Tendencia de corto plazo alcista: SMA20 (339.85) por encima de SMA50 (331.58). |
| TMO | Health Care | 13 | HOLD | $673.47 | Tendencia de corto plazo alcista: SMA20 (692.11) por encima de SMA50 (687.11). |
| BA | Industrials | -60 | SELL | $157.93 | Tendencia de corto plazo bajista: SMA20 (165.95) por debajo de SMA50 (176.07). |
| TWLO | Information Technology | -60 | SELL | $172.73 | Tendencia de corto plazo bajista: SMA20 (188.49) por debajo de SMA50 (226.67). |
| WSM | Consumer Discretionary | -60 | SELL | $183.01 | Tendencia de corto plazo bajista: SMA20 (214.16) por debajo de SMA50 (235.62). |
| CIEN | Information Technology | -62 | SELL | $229.56 | Tendencia de corto plazo bajista: SMA20 (266.35) por debajo de SMA50 (313.73). |
| NVR | Consumer Discretionary | -62 | SELL | $5350.17 | Tendencia de corto plazo bajista: SMA20 (5686.70) por debajo de SMA50 (5871.98). |
| ROST | Consumer Discretionary | -62 | SELL | $190.05 | Tendencia de corto plazo bajista: SMA20 (214.04) por debajo de SMA50 (224.51). |
| LYB | Materials | -64 | SELL | $51.01 | Tendencia de corto plazo bajista: SMA20 (56.57) por debajo de SMA50 (59.79). |
| ORCL | Information Technology | -64 | SELL | $96.90 | Tendencia de corto plazo bajista: SMA20 (108.33) por debajo de SMA50 (122.10). |
| TRMB | Information Technology | -64 | SELL | $53.30 | Tendencia de corto plazo bajista: SMA20 (54.38) por debajo de SMA50 (57.88). |
| MSFT | Information Technology | -68 | SELL | $441.72 | Tendencia de corto plazo bajista: SMA20 (486.00) por debajo de SMA50 (511.78). |
| NOW | Information Technology | -69 | SELL | $80.25 | Tendencia de corto plazo bajista: SMA20 (90.40) por debajo de SMA50 (115.15). |
| ADBE | Information Technology | -71 | SELL | $201.36 | Tendencia de corto plazo bajista: SMA20 (225.31) por debajo de SMA50 (237.64). |
| FIS | Financials | -71 | SELL | $23.59 | Tendencia de corto plazo bajista: SMA20 (26.74) por debajo de SMA50 (31.40). |
| CRM | Information Technology | -72 | SELL | $168.48 | Tendencia de corto plazo bajista: SMA20 (191.18) por debajo de SMA50 (216.01). |
| NVDA | Information Technology | -75 | SELL | $126.35 | Tendencia de corto plazo bajista: SMA20 (147.52) por debajo de SMA50 (186.65). |

#### Detalle de razonamiento (señales destacadas)

**NCLH** (score 72, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (17.92) por encima de SMA50 (16.92).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 11.0%.
  - RSI 64: zona neutral.
**APP** (score 71, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (400.69) por encima de SMA50 (332.36).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 15.7%.
  - RSI 64: zona neutral.
**CVNA** (score 71, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (71.15) por encima de SMA50 (67.20).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 9.0%.
  - RSI 60: zona neutral.
**BIIB** (score 67, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (269.41) por encima de SMA50 (251.67).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 14.4%.
  - RSI 72: sobrecompra, riesgo de corrección.
**CHTR** (score 65, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (148.06) por encima de SMA50 (126.34).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 19.2%.
  - RSI 75: sobrecompra, riesgo de corrección.
**CBOE** (score 64, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (367.17) por encima de SMA50 (337.75).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 7.6%.
  - RSI 64: zona neutral.
**GEN** (score 62, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (30.74) por encima de SMA50 (27.65).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 6.1%.
  - RSI 61: zona neutral.
**HAS** (score 59, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (114.95) por encima de SMA50 (110.32).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 6.4%.
  - RSI 56: zona neutral.
**TKO** (score 59, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (196.89) por encima de SMA50 (187.12).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 9.5%.
  - RSI 83: sobrecompra, riesgo de corrección.
  - Compra bloqueada por sobrecompra extrema (RSI 83 >= 80): se espera una corrección antes de entrar.
**CMG** (score 56, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (37.33) por encima de SMA50 (33.82).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 5.3%.
  - RSI 66: zona neutral.
**STZ** (score 54, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (143.15) por encima de SMA50 (135.69).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 1.9%.
  - RSI 53: zona neutral.
**NDAQ** (score 54, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (109.04) por encima de SMA50 (103.36).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 6.1%.
  - RSI 75: sobrecompra, riesgo de corrección.
**VRSK** (score 53, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (204.66) por encima de SMA50 (194.88).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 3.7%.
  - RSI 63: zona neutral.
**LH** (score 52, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (374.24) por encima de SMA50 (350.48).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 1.9%.
  - RSI 57: zona neutral.
**RCL** (score 52, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (320.49) por encima de SMA50 (306.09).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 4.4%.
  - RSI 65: zona neutral.
**MAR** (score 48, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (421.81) por encima de SMA50 (402.81).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 1.3%.
  - RSI 57: zona neutral.
**J** (score 46, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (152.86) por encima de SMA50 (148.73).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 3.6%.
  - RSI 46: zona neutral.
**ALL** (score 42, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (266.39) por encima de SMA50 (253.98).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -3.5%.
  - RSI 44: zona neutral.
**CRL** (score 26, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (339.85) por encima de SMA50 (331.58).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -1.5%.
  - RSI 50: zona neutral.
**TMO** (score 13, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (692.11) por encima de SMA50 (687.11).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -1.8%.
  - RSI 45: zona neutral.
**BA** (score -60, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (165.95) por debajo de SMA50 (176.07).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -4.0%.
  - RSI 47: zona neutral.
**TWLO** (score -60, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (188.49) por debajo de SMA50 (226.67).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -4.5%.
  - RSI 45: zona neutral.
**WSM** (score -60, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (214.16) por debajo de SMA50 (235.62).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -13.8%.
  - RSI 13: sobreventa, posible rebote.
**CIEN** (score -62, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (266.35) por debajo de SMA50 (313.73).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -5.5%.
  - RSI 42: zona neutral.
**NVR** (score -62, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (5686.70) por debajo de SMA50 (5871.98).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -11.1%.
  - RSI 45: zona neutral.
**ROST** (score -62, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (214.04) por debajo de SMA50 (224.51).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -14.7%.
  - RSI 24: sobreventa, posible rebote.
**LYB** (score -64, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (56.57) por debajo de SMA50 (59.79).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -9.4%.
  - RSI 26: sobreventa, posible rebote.
**ORCL** (score -64, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (108.33) por debajo de SMA50 (122.10).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -6.7%.
  - RSI 39: zona neutral.
**TRMB** (score -64, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (54.38) por debajo de SMA50 (57.88).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -3.5%.
  - RSI 56: zona neutral.
**MSFT** (score -68, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (486.00) por debajo de SMA50 (511.78).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -9.8%.
  - RSI 30: zona neutral.
**NOW** (score -69, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (90.40) por debajo de SMA50 (115.15).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -12.9%.
  - RSI 32: zona neutral.
**ADBE** (score -71, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (225.31) por debajo de SMA50 (237.64).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -13.5%.
  - RSI 35: zona neutral.
**FIS** (score -71, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (26.74) por debajo de SMA50 (31.40).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -14.6%.
  - RSI 35: zona neutral.
**CRM** (score -72, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (191.18) por debajo de SMA50 (216.01).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -14.6%.
  - RSI 37: zona neutral.
**NVDA** (score -75, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (147.52) por debajo de SMA50 (186.65).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -15.2%.
  - RSI 42: zona neutral.

---
_Generado automáticamente el 2026-12-10T20:06:46.298Z. Fuente de datos: Yahoo Finance (público, retrasado). No constituye asesoría financiera._
## Análisis cualitativo de cierre (agente con búsqueda web)

La búsqueda web no devolvió un resumen verificable del cierre del 2026-12-10. Lo único encontrado: el 8-dic el S&P 500 subió 0.5% a 7,257.08, y se mencionó que el IPC de noviembre se publicaba el 10-dic (posible catalizador, sin confirmar el efecto). No se afirma causa del movimiento de hoy. Datos propios: core -1.58% y satellite -10.17% acumulado; total -1.9% en el día.

### Core (largo plazo)

- **JNJ**: el 8-dic presentó su Enterprise Business Review: crecimiento de ventas 7-9% CAGR 2026-2032, guía 2027 de ventas operativas +5-6% y EPS ajustado $10.90-$11.10, FCF de $30B en 2029. Es consistente con el caso alcista; el gatillo de venta vigente (payout ratio >100% haría insostenible el dividendo) no fue confirmado ni desmentido por la noticia, por eso se envió alerta.

No se encontró noticia fechada de hoy para el resto de los tickers del core (MSFT, PG, KO, XOM, CVX, JPM, V, LMT, TXN) ni del satellite; no se mencionan.

### Fuentes

- [Johnson & Johnson outlines strategy for accelerating growth and innovation](https://finviz.com/news/430969/johnson-johnson-outlines-strategy-for-accelerating-growth-and-innovation)
- [How major US stock indexes fared Tuesday 12/8/2026](https://www.lanacion.com.ar/usa/how-major-us-stock-indexes-fared-tuesday-1282026-nid08122026/)

⚠️ Este análisis cualitativo es generado por un agente con búsqueda web, no está validado por backtest, y sigue siendo parte de una simulación 100% educativa — no es asesoría financiera real.
