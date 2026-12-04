# Reporte diario de inversión (simulado) — 2026-12-04

> ⚠️ **Simulación educativa con dinero ficticio.** No es asesoría financiera real ni una recomendación de inversión. No constituye asesoría financiera.

## Resumen combinado (core + satellite)

- Capital inicial total: $1000.00
- Valor total hoy: **$982.68**
- P&L acumulado: $-17.32 (-1.73%)
- Core (70%, largo plazo): $701.34 (+0.19%) | Satellite (30%, técnico): $281.34 (-6.22%)

**Régimen de mercado: BAJISTA** (benchmark vs su SMA200) — _solo informativo, no bloquea trades del satellite: lo probamos como filtro y empeoró el resultado fuera de muestra (ver validación multi-régimen)._

## Panorama de riesgo macro (contexto, no predicción)

- **VIX**: 20.33 — ELEVADO (Por encima del promedio histórico (~15-20).) Variación 10d: -6.3 pts.
- **Curva de rendimientos (10 años vs 3 meses)**: +0.81 pts — normal (sin inversión).
- **Spread de crédito (proxy HYG vs LQD, 20d)**: 0.07 pts — normal.
- **Índice dólar (DXY)**: 104.90 (variación 10d: +1.09)

## 🏛️ Core — largo plazo, dividendos (70% del capital)

Comprado una sola vez, en partes iguales, en empresas de calidad con dividendo real. No se tradea con señales técnicas diarias — la lógica acá es "ser dueño y aguantar", no "adivinar el próximo movimiento".

| Ticker | Sector | Shares | Costo prom. | Precio actual | Valor total | % del sleeve | P&L no realizado | Último dividendo (de la empresa) | Cobrado este año | Cobrado desde el inicio |
|---|---|---|---|---|---|---|---|---|---|---|
| JNJ | Health Care | 0.270 | $259.61 | $267.64 | $72.16 | 10.3% | $2.16 (+3.09%) | $1.3400/acción (2026-11-24) | $0.00 | $0.00 |
| PG | Consumer Staples | 0.442 | $158.20 | $175.99 | $77.87 | 11.1% | $7.87 (+11.25%) | $1.0890/acción (2026-10-23) | $0.00 | $0.00 |
| KO | Consumer Staples | 0.755 | $92.72 | $95.18 | $71.85 | 10.2% | $1.85 (+2.64%) | $0.5300/acción (2026-12-01) | $0.00 | $0.00 |
| XOM | Energy | 0.395 | $177.30 | $162.05 | $63.98 | 9.1% | $-6.02 (-8.60%) | $1.0700/acción (2026-11-16) | $0.00 | $0.00 |
| CVX | Energy | 0.311 | $224.78 | $212.63 | $66.22 | 9.4% | $-3.78 (-5.41%) | $1.7800/acción (2026-11-18) | $0.00 | $0.00 |
| JPM | Financials | 0.209 | $335.73 | $317.42 | $66.18 | 9.4% | $-3.82 (-5.46%) | $1.6500/acción (2026-10-06) | $0.00 | $0.00 |
| MSFT | Information Technology | 0.131 | $532.73 | $448.96 | $58.99 | 8.4% | $-11.01 (-15.72%) | $0.9800/acción (2026-11-19) | $0.00 | $0.00 |
| V | Financials | 0.172 | $406.96 | $430.36 | $74.03 | 10.6% | $4.03 (+5.75%) | $0.7800/acción (2026-11-10) | $0.00 | $0.00 |
| LMT | Industrials | 0.127 | $549.38 | $624.32 | $79.55 | 11.3% | $9.55 (+13.64%) | $3.6000/acción (2026-12-01) | $0.00 | $0.00 |
| TXN | Information Technology | 0.249 | $279.65 | $283.12 | $70.51 | 10.1% | $0.86 (+1.24%) | $1.5200/acción (2026-10-30) | $0.00 | $0.00 |

**Dividendos acumulados desde el inicio: $0.00**

## 🛰️ Satellite — técnico, corto/mediano plazo (30% del capital)

El motor multi-factor sobre el S&P 500 completo (SMA, momentum, RSI). ⚠️ Esta porción **no tiene edge validado fuera de muestra** — ver `GRADUATION_CRITERIA.md`. Es la parte de aprendizaje/experimentación, con riesgo acotado al 30% del capital.

| Ticker | Sector | Shares | Costo prom. | Precio actual | Valor total | % del sleeve | P&L no realizado |
|---|---|---|---|---|---|---|---|
| ISRG | Health Care | 0.221 | $438.48 | $421.00 | $93.17 | 33.1% | $-3.87 (-3.99%) |
| TMO | Health Care | 0.114 | $690.08 | $702.48 | $80.40 | 28.6% | $1.42 (+1.80%) |
| CRL | Health Care | 0.062 | $339.66 | $361.06 | $22.43 | 8.0% | $1.33 (+6.30%) |
| MAR | Consumer Discretionary | 0.027 | $396.80 | $422.52 | $11.25 | 4.0% | $0.68 (+6.48%) |
| J | Industrials | 0.327 | $154.68 | $154.79 | $50.58 | 18.0% | $0.03 (+0.07%) |
| ALL | Financials | 0.038 | $268.70 | $265.89 | $10.03 | 3.6% | $-0.11 (-1.05%) |

### Concentración y correlación (informativo)

- Posiciones: 6 · N efectivo por peso (1/HHI): **3.89**
- Correlación promedio entre posiciones (retornos diarios, últimas 60 ruedas): **0.16** → N efectivo ajustado por correlación: **2.64**
- Por sector: Health Care 73% · Industrials 19% · Consumer Discretionary 4% · Financials 4%

_Solo mide el riesgo; no cambia decisiones. Un tope sectorial y otras formas de diversificar ya se probaron y empeoraron el resultado fuera de muestra (ver `GRADUATION_CRITERIA.md`)._

### Movimientos ejecutados hoy

_No se ejecutaron movimientos hoy._

### Señales destacadas (top 15 + posiciones abiertas, de 503 tickers evaluados)

| Ticker | Sector | Score | Señal | Precio | Motivo principal |
|---|---|---|---|---|---|
| GPN | Financials | 78 | BUY | $94.33 | Tendencia de corto plazo alcista: SMA20 (93.28) por encima de SMA50 (88.46). |
| TTWO | Communication Services | 78 | BUY | $228.44 | Tendencia de corto plazo alcista: SMA20 (222.46) por encima de SMA50 (210.99). |
| ARES | Financials | 77 | BUY | $138.09 | Tendencia de corto plazo alcista: SMA20 (133.77) por encima de SMA50 (125.79). |
| EL | Consumer Staples | 76 | BUY | $114.67 | Tendencia de corto plazo alcista: SMA20 (109.90) por encima de SMA50 (104.81). |
| ACN | Information Technology | 75 | BUY | $257.99 | Tendencia de corto plazo alcista: SMA20 (241.39) por encima de SMA50 (230.65). |
| CDW | Information Technology | 75 | BUY | $183.75 | Tendencia de corto plazo alcista: SMA20 (169.81) por encima de SMA50 (156.78). |
| NCLH | Consumer Discretionary | 74 | BUY | $18.61 | Tendencia de corto plazo alcista: SMA20 (17.89) por encima de SMA50 (16.60). |
| RCL | Consumer Discretionary | 74 | BUY | $329.77 | Tendencia de corto plazo alcista: SMA20 (321.52) por encima de SMA50 (299.95). |
| TKO | Communication Services | 73 | BUY | $207.47 | Tendencia de corto plazo alcista: SMA20 (194.10) por encima de SMA50 (184.65). |
| CCI | Real Estate | 71 | BUY | $85.40 | Tendencia de corto plazo alcista: SMA20 (85.49) por encima de SMA50 (81.39). |
| IR | Industrials | 71 | BUY | $87.84 | Tendencia de corto plazo alcista: SMA20 (84.48) por encima de SMA50 (80.59). |
| CLX | Consumer Staples | 70 | BUY | $113.39 | Tendencia de corto plazo alcista: SMA20 (108.04) por encima de SMA50 (94.34). |
| CPAY | Financials | 70 | BUY | $464.21 | Tendencia de corto plazo alcista: SMA20 (453.97) por encima de SMA50 (423.22). |
| REGN | Health Care | 70 | BUY | $1019.66 | Tendencia de corto plazo alcista: SMA20 (958.35) por encima de SMA50 (864.15). |
| AMGN | Health Care | 69 | BUY | $484.64 | Tendencia de corto plazo alcista: SMA20 (462.40) por encima de SMA50 (443.02). |
| CRL | Health Care | 64 | BUY | $361.06 | Tendencia de corto plazo alcista: SMA20 (340.99) por encima de SMA50 (328.02). |
| MAR | Consumer Discretionary | 56 | BUY | $422.52 | Tendencia de corto plazo alcista: SMA20 (420.92) por encima de SMA50 (397.20). |
| ALL | Financials | 51 | BUY | $265.89 | Tendencia de corto plazo alcista: SMA20 (264.68) por encima de SMA50 (250.72). |
| J | Industrials | 45 | BUY | $154.79 | Tendencia de corto plazo alcista: SMA20 (153.40) por encima de SMA50 (147.52). |
| TMO | Health Care | 27 | HOLD | $702.48 | Tendencia de corto plazo alcista: SMA20 (694.89) por encima de SMA50 (685.34). |
| ISRG | Health Care | 8 | HOLD | $421.00 | Tendencia de corto plazo alcista: SMA20 (430.29) por encima de SMA50 (429.47). |
| FSLR | Information Technology | -45 | SELL | $149.35 | Tendencia de corto plazo bajista: SMA20 (160.08) por debajo de SMA50 (170.70). |
| IBKR | Financials | -45 | SELL | $74.79 | Tendencia de corto plazo bajista: SMA20 (77.01) por debajo de SMA50 (80.95). |
| AMD | Information Technology | -47 | SELL | $450.55 | Tendencia de corto plazo bajista: SMA20 (479.20) por debajo de SMA50 (530.88). |
| JBL | Information Technology | -47 | SELL | $247.26 | Tendencia de corto plazo bajista: SMA20 (246.13) por debajo de SMA50 (271.89). |
| CDNS | Information Technology | -48 | SELL | $292.50 | Tendencia de corto plazo bajista: SMA20 (310.34) por debajo de SMA50 (324.27). |
| FLEX | Information Technology | -49 | SELL | $74.29 | Tendencia de corto plazo bajista: SMA20 (74.32) por debajo de SMA50 (88.81). |
| AVGO | Information Technology | -52 | SELL | $315.34 | Tendencia de corto plazo bajista: SMA20 (328.78) por debajo de SMA50 (337.37). |
| SNPS | Information Technology | -52 | SELL | $407.64 | Tendencia de corto plazo bajista: SMA20 (434.33) por debajo de SMA50 (453.42). |
| LRCX | Information Technology | -53 | SELL | $197.50 | Tendencia de corto plazo bajista: SMA20 (207.53) por debajo de SMA50 (250.84). |
| WSM | Consumer Discretionary | -55 | SELL | $190.90 | Tendencia de corto plazo bajista: SMA20 (228.54) por debajo de SMA50 (238.95). |
| AMAT | Information Technology | -59 | SELL | $321.87 | Tendencia de corto plazo bajista: SMA20 (344.45) por debajo de SMA50 (404.54). |
| NVDA | Information Technology | -60 | SELL | $137.97 | Tendencia de corto plazo bajista: SMA20 (156.82) por debajo de SMA50 (194.40). |
| ADI | Information Technology | -64 | SELL | $353.77 | Tendencia de corto plazo bajista: SMA20 (370.12) por debajo de SMA50 (391.60). |
| COIN | Financials | -65 | SELL | $91.56 | Tendencia de corto plazo bajista: SMA20 (114.31) por debajo de SMA50 (148.53). |
| ORCL | Information Technology | -67 | SELL | $97.34 | Tendencia de corto plazo bajista: SMA20 (113.03) por debajo de SMA50 (125.19). |

#### Detalle de razonamiento (señales destacadas)

**GPN** (score 78, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (93.28) por encima de SMA50 (88.46).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 12.9%.
  - RSI 54: zona neutral.
**TTWO** (score 78, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (222.46) por encima de SMA50 (210.99).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 9.5%.
  - RSI 50: zona neutral.
**ARES** (score 77, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (133.77) por encima de SMA50 (125.79).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 11.0%.
  - RSI 55: zona neutral.
**EL** (score 76, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (109.90) por encima de SMA50 (104.81).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 13.0%.
  - RSI 55: zona neutral.
**ACN** (score 75, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (241.39) por encima de SMA50 (230.65).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 18.0%.
  - RSI 54: zona neutral.
**CDW** (score 75, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (169.81) por encima de SMA50 (156.78).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 10.1%.
  - RSI 59: zona neutral.
**NCLH** (score 74, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (17.89) por encima de SMA50 (16.60).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 9.1%.
  - RSI 55: zona neutral.
**RCL** (score 74, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (321.52) por encima de SMA50 (299.95).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 8.8%.
  - RSI 53: zona neutral.
**TKO** (score 73, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (194.10) por encima de SMA50 (184.65).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 14.3%.
  - RSI 62: zona neutral.
**CCI** (score 71, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (85.49) por encima de SMA50 (81.39).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 4.2%.
  - RSI 36: zona neutral.
**IR** (score 71, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (84.48) por encima de SMA50 (80.59).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 9.1%.
  - RSI 57: zona neutral.
**CLX** (score 70, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (108.04) por encima de SMA50 (94.34).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 8.1%.
  - RSI 58: zona neutral.
**CPAY** (score 70, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (453.97) por encima de SMA50 (423.22).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 6.9%.
  - RSI 51: zona neutral.
**REGN** (score 70, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (958.35) por encima de SMA50 (864.15).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 10.5%.
  - RSI 66: zona neutral.
**AMGN** (score 69, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (462.40) por encima de SMA50 (443.02).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 11.1%.
  - RSI 60: zona neutral.
**CRL** (score 64, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (340.99) por encima de SMA50 (328.02).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 10.1%.
  - RSI 62: zona neutral.
**MAR** (score 56, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (420.92) por encima de SMA50 (397.20).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 2.0%.
  - RSI 50: zona neutral.
**ALL** (score 51, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (264.68) por encima de SMA50 (250.72).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 0.1%.
  - RSI 49: zona neutral.
**J** (score 45, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (153.40) por encima de SMA50 (147.52).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 0.4%.
  - RSI 46: zona neutral.
**TMO** (score 27, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (694.89) por encima de SMA50 (685.34).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 2.0%.
  - RSI 51: zona neutral.
**ISRG** (score 8, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (430.29) por encima de SMA50 (429.47).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: 3.4%.
  - RSI 40: zona neutral.
**FSLR** (score -45, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (160.08) por debajo de SMA50 (170.70).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -1.7%.
  - RSI 33: zona neutral.
**IBKR** (score -45, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (77.01) por debajo de SMA50 (80.95).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -0.9%.
  - RSI 38: zona neutral.
**AMD** (score -47, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (479.20) por debajo de SMA50 (530.88).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -7.9%.
  - RSI 39: zona neutral.
**JBL** (score -47, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (246.13) por debajo de SMA50 (271.89).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: 0.3%.
  - RSI 47: zona neutral.
**CDNS** (score -48, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (310.34) por debajo de SMA50 (324.27).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -4.1%.
  - RSI 36: zona neutral.
**FLEX** (score -49, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (74.32) por debajo de SMA50 (88.81).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: 0.1%.
  - RSI 49: zona neutral.
**AVGO** (score -52, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (328.78) por debajo de SMA50 (337.37).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -9.0%.
  - RSI 41: zona neutral.
**SNPS** (score -52, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (434.33) por debajo de SMA50 (453.42).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -5.4%.
  - RSI 36: zona neutral.
**LRCX** (score -53, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (207.53) por debajo de SMA50 (250.84).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -2.9%.
  - RSI 41: zona neutral.
**WSM** (score -55, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (228.54) por debajo de SMA50 (238.95).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -13.5%.
  - RSI 16: sobreventa, posible rebote.
**AMAT** (score -59, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (344.45) por debajo de SMA50 (404.54).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -5.0%.
  - RSI 40: zona neutral.
**NVDA** (score -60, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (156.82) por debajo de SMA50 (194.40).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -5.3%.
  - RSI 40: zona neutral.
**ADI** (score -64, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (370.12) por debajo de SMA50 (391.60).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -6.3%.
  - RSI 41: zona neutral.
**COIN** (score -65, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (114.31) por debajo de SMA50 (148.53).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -15.9%.
  - RSI 24: sobreventa, posible rebote.
**ORCL** (score -67, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (113.03) por debajo de SMA50 (125.19).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -12.0%.
  - RSI 29: sobreventa, posible rebote.

---
_Generado automáticamente el 2026-12-04T20:07:01.257Z. Fuente de datos: Yahoo Finance (público, retrasado). No constituye asesoría financiera._
## Análisis cualitativo de cierre (agente con búsqueda web)

**Resumen del día:** las búsquedas web no devolvieron una crónica verificable del cierre del 2026-12-04 (los resultados eran de otras fechas, la más reciente del 1-dic-2026: S&P 500 ~7.404 y Nasdaq +1,31%, con tech al frente y rendimientos de bonos al alza tras datos económicos fuertes y un salto del petróleo). Según los datos propios del bot, el total combinado quedó en $982.68 (-0,09% vs. el cierre previo). No se atribuye el movimiento de hoy a ninguna causa específica para no inventar.

### Core (largo plazo)
No se encontró noticia relevante y fechada de hoy para ningún ticker del core. Contexto no verificado para hoy: informes recientes sobre petróleo volátil por conflicto en Medio Oriente, relevante para XOM/CVX (en pérdida de ~-8,6% y ~-5,4% sobre costo); no cambia el veredicto de research-notes. JNJ es la única posición abierta con gatillo de venta (payout ratio >100%), motivo de la alerta enviada por email.

### Satellite (técnico)
No se encontró noticia relevante de hoy para las posiciones ni las señales destacadas. Hoy no hubo trades.

### Fuentes
- [US STOCKS-Wall St ends higher as bruised AI trade steadies](https://www.devdiscourse.com/article/international/4014877-us-stocks-wall-st-ends-higher-as-bruised-ai-trade-steadies)
- [How major US stock indexes fared Tuesday, 12/1/2026](https://www.lanacion.com.ar/usa/how-major-us-stock-indexes-fared-tuesday-1212026-nid01122026/)
- [Exxon, Chevron on Way to Best Month Since 2022](https://www.ttnews.com/articles/exxon-chevron-best-month-22)

⚠️ Este análisis cualitativo es generado por un agente con búsqueda web, no está validado por backtest, y sigue siendo parte de una simulación 100% educativa — no es asesoría financiera real.
