# Reporte diario de inversión (simulado) — 2026-12-02

> ⚠️ **Simulación educativa con dinero ficticio.** No es asesoría financiera real ni una recomendación de inversión. No constituye asesoría financiera.

## Resumen combinado (core + satellite)

- Capital inicial total: $1000.00
- Valor total hoy: **$986.85**
- P&L acumulado: $-13.15 (-1.31%)
- Core (70%, largo plazo): $705.79 (+0.83%) | Satellite (30%, técnico): $281.06 (-6.31%)

**Régimen de mercado: ALCISTA** (benchmark vs su SMA200) — _solo informativo, no bloquea trades del satellite: lo probamos como filtro y empeoró el resultado fuera de muestra (ver validación multi-régimen)._

## Panorama de riesgo macro (contexto, no predicción)

- **VIX**: 18.52 — CALMA (Dentro del rango histórico normal.) Variación 10d: -9.9 pts.
- **Curva de rendimientos (10 años vs 3 meses)**: +0.86 pts — normal (sin inversión).
- **Spread de crédito (proxy HYG vs LQD, 20d)**: 0.03 pts — normal.
- **Índice dólar (DXY)**: 104.84 (variación 10d: +0.98)

## 🏛️ Core — largo plazo, dividendos (70% del capital)

Comprado una sola vez, en partes iguales, en empresas de calidad con dividendo real. No se tradea con señales técnicas diarias — la lógica acá es "ser dueño y aguantar", no "adivinar el próximo movimiento".

| Ticker | Sector | Shares | Costo prom. | Precio actual | Valor total | % del sleeve | P&L no realizado | Último dividendo (de la empresa) | Cobrado este año | Cobrado desde el inicio |
|---|---|---|---|---|---|---|---|---|---|---|
| JNJ | Health Care | 0.270 | $259.61 | $267.28 | $72.07 | 10.2% | $2.07 (+2.95%) | $1.3400/acción (2026-11-24) | $0.00 | $0.00 |
| PG | Consumer Staples | 0.442 | $158.20 | $174.09 | $77.03 | 10.9% | $7.03 (+10.05%) | $1.0890/acción (2026-10-23) | $0.00 | $0.00 |
| KO | Consumer Staples | 0.755 | $92.72 | $94.95 | $71.68 | 10.2% | $1.68 (+2.39%) | $0.5300/acción (2026-12-01) | $0.00 | $0.00 |
| XOM | Energy | 0.395 | $177.30 | $163.16 | $64.42 | 9.1% | $-5.58 (-7.98%) | $1.0700/acción (2026-11-16) | $0.00 | $0.00 |
| CVX | Energy | 0.311 | $224.78 | $215.26 | $67.04 | 9.5% | $-2.96 (-4.24%) | $1.7800/acción (2026-11-18) | $0.00 | $0.00 |
| JPM | Financials | 0.209 | $335.73 | $325.89 | $67.95 | 9.6% | $-2.05 (-2.93%) | $1.6500/acción (2026-10-06) | $0.00 | $0.00 |
| MSFT | Information Technology | 0.131 | $532.73 | $475.94 | $62.54 | 8.9% | $-7.46 (-10.66%) | $0.9800/acción (2026-11-19) | $0.00 | $0.00 |
| V | Financials | 0.172 | $406.96 | $433.08 | $74.49 | 10.6% | $4.49 (+6.42%) | $0.7800/acción (2026-11-10) | $0.00 | $0.00 |
| LMT | Industrials | 0.127 | $549.38 | $602.98 | $76.83 | 10.9% | $6.83 (+9.76%) | $3.6000/acción (2026-12-01) | $0.00 | $0.00 |
| TXN | Information Technology | 0.249 | $279.65 | $288.10 | $71.75 | 10.2% | $2.10 (+3.02%) | $1.5200/acción (2026-10-30) | $0.00 | $0.00 |

**Dividendos acumulados desde el inicio: $0.00**

## 🛰️ Satellite — técnico, corto/mediano plazo (30% del capital)

El motor multi-factor sobre el S&P 500 completo (SMA, momentum, RSI). ⚠️ Esta porción **no tiene edge validado fuera de muestra** — ver `GRADUATION_CRITERIA.md`. Es la parte de aprendizaje/experimentación, con riesgo acotado al 30% del capital.

| Ticker | Sector | Shares | Costo prom. | Precio actual | Valor total | % del sleeve | P&L no realizado |
|---|---|---|---|---|---|---|---|
| ISRG | Health Care | 0.221 | $438.48 | $422.33 | $93.47 | 33.3% | $-3.57 (-3.68%) |
| TMO | Health Care | 0.114 | $690.08 | $704.51 | $80.64 | 28.7% | $1.65 (+2.09%) |
| CRL | Health Care | 0.062 | $339.66 | $363.03 | $22.55 | 8.0% | $1.45 (+6.88%) |
| MAR | Consumer Discretionary | 0.027 | $396.80 | $427.39 | $11.38 | 4.1% | $0.81 (+7.71%) |
| J | Industrials | 0.327 | $154.68 | $151.40 | $49.47 | 17.6% | $-1.07 (-2.12%) |
| ALL | Financials | 0.038 | $268.70 | $267.13 | $10.08 | 3.6% | $-0.06 (-0.58%) |

### Concentración y correlación (informativo)

- Posiciones: 6 · N efectivo por peso (1/HHI): **3.89**
- Correlación promedio entre posiciones (retornos diarios, últimas 60 ruedas): **0.17** → N efectivo ajustado por correlación: **2.63**
- Por sector: Health Care 73% · Industrials 18% · Consumer Discretionary 4% · Financials 4%

_Solo mide el riesgo; no cambia decisiones. Un tope sectorial y otras formas de diversificar ya se probaron y empeoraron el resultado fuera de muestra (ver `GRADUATION_CRITERIA.md`)._

### Movimientos ejecutados hoy

_No se ejecutaron movimientos hoy._

### Señales destacadas (top 15 + posiciones abiertas, de 503 tickers evaluados)

| Ticker | Sector | Score | Señal | Precio | Motivo principal |
|---|---|---|---|---|---|
| GPN | Financials | 83 | BUY | $96.28 | Tendencia de corto plazo alcista: SMA20 (93.39) por encima de SMA50 (88.07). |
| MRNA | Health Care | 79 | BUY | $252.70 | Tendencia de corto plazo alcista: SMA20 (230.72) por encima de SMA50 (218.29). |
| NCLH | Consumer Discretionary | 76 | BUY | $19.21 | Tendencia de corto plazo alcista: SMA20 (17.82) por encima de SMA50 (16.42). |
| TTWO | Communication Services | 76 | BUY | $241.46 | Tendencia de corto plazo alcista: SMA20 (220.75) por encima de SMA50 (210.05). |
| EL | Consumer Staples | 75 | BUY | $117.80 | Tendencia de corto plazo alcista: SMA20 (109.31) por encima de SMA50 (104.07). |
| ARES | Financials | 74 | BUY | $137.68 | Tendencia de corto plazo alcista: SMA20 (133.40) por encima de SMA50 (125.07). |
| RCL | Consumer Discretionary | 73 | BUY | $329.39 | Tendencia de corto plazo alcista: SMA20 (321.11) por encima de SMA50 (296.05). |
| CDW | Information Technology | 71 | BUY | $173.99 | Tendencia de corto plazo alcista: SMA20 (167.89) por encima de SMA50 (155.18). |
| TKO | Communication Services | 71 | BUY | $203.71 | Tendencia de corto plazo alcista: SMA20 (192.66) por encima de SMA50 (183.90). |
| BBY | Consumer Discretionary | 69 | BUY | $104.40 | Tendencia de corto plazo alcista: SMA20 (101.84) por encima de SMA50 (95.86). |
| LOW | Consumer Discretionary | 68 | BUY | $237.06 | Tendencia de corto plazo alcista: SMA20 (228.99) por encima de SMA50 (207.19). |
| GEN | Information Technology | 67 | BUY | $31.54 | Tendencia de corto plazo alcista: SMA20 (30.16) por encima de SMA50 (26.48). |
| NDAQ | Financials | 67 | BUY | $113.30 | Tendencia de corto plazo alcista: SMA20 (107.86) por encima de SMA50 (101.22). |
| DIS | Communication Services | 67 | BUY | $131.11 | Tendencia de corto plazo alcista: SMA20 (121.53) por encima de SMA50 (113.55). |
| FERG | Industrials | 66 | BUY | $259.60 | Tendencia de corto plazo alcista: SMA20 (252.10) por encima de SMA50 (236.27). |
| CRL | Health Care | 61 | BUY | $363.03 | Tendencia de corto plazo alcista: SMA20 (336.95) por encima de SMA50 (325.05). |
| MAR | Consumer Discretionary | 54 | BUY | $427.39 | Tendencia de corto plazo alcista: SMA20 (420.64) por encima de SMA50 (394.31). |
| ALL | Financials | 43 | BUY | $267.13 | Tendencia de corto plazo alcista: SMA20 (264.98) por encima de SMA50 (249.19). |
| J | Industrials | 36 | BUY | $151.40 | Tendencia de corto plazo alcista: SMA20 (153.64) por encima de SMA50 (147.20). |
| TMO | Health Care | 32 | HOLD | $704.51 | Tendencia de corto plazo alcista: SMA20 (694.29) por encima de SMA50 (684.32). |
| ISRG | Health Care | 4 | HOLD | $422.33 | Tendencia de corto plazo alcista: SMA20 (435.91) por encima de SMA50 (428.66). |
| APTV | Consumer Discretionary | -48 | SELL | $37.56 | Tendencia de corto plazo bajista: SMA20 (38.58) por debajo de SMA50 (41.82). |
| NWS | Communication Services | -48 | SELL | $28.78 | Tendencia de corto plazo bajista: SMA20 (29.21) por debajo de SMA50 (31.07). |
| ADM | Consumer Staples | -50 | SELL | $67.70 | Tendencia de corto plazo bajista: SMA20 (68.56) por debajo de SMA50 (75.06). |
| FCX | Materials | -50 | SELL | $53.51 | Tendencia de corto plazo bajista: SMA20 (54.74) por debajo de SMA50 (63.37). |
| NWSA | Communication Services | -50 | SELL | $25.94 | Tendencia de corto plazo bajista: SMA20 (26.38) por debajo de SMA50 (28.20). |
| NVDA | Information Technology | -50 | SELL | $152.71 | Tendencia de corto plazo bajista: SMA20 (161.75) por debajo de SMA50 (197.95). |
| SKYD | Communication Services | -51 | SELL | $6.47 | Tendencia de corto plazo bajista: SMA20 (7.15) por debajo de SMA50 (8.02). |
| BG | Consumer Staples | -53 | SELL | $92.63 | Tendencia de corto plazo bajista: SMA20 (94.55) por debajo de SMA50 (100.03). |
| AMAT | Information Technology | -54 | SELL | $335.23 | Tendencia de corto plazo bajista: SMA20 (345.73) por debajo de SMA50 (410.25). |
| COIN | Financials | -55 | SELL | $108.06 | Tendencia de corto plazo bajista: SMA20 (119.28) por debajo de SMA50 (152.69). |
| LRCX | Information Technology | -55 | SELL | $201.80 | Tendencia de corto plazo bajista: SMA20 (207.86) por debajo de SMA50 (255.39). |
| ORCL | Information Technology | -57 | SELL | $108.18 | Tendencia de corto plazo bajista: SMA20 (114.77) por debajo de SMA50 (126.77). |
| TPL | Energy | -61 | SELL | $273.96 | Tendencia de corto plazo bajista: SMA20 (274.52) por debajo de SMA50 (314.46). |
| ADI | Information Technology | -64 | SELL | $356.56 | Tendencia de corto plazo bajista: SMA20 (372.74) por debajo de SMA50 (392.66). |
| SNDK | Information Technology | -68 | SELL | $90.91 | Tendencia de corto plazo bajista: SMA20 (123.36) por debajo de SMA50 (168.42). |

#### Detalle de razonamiento (señales destacadas)

**GPN** (score 83, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (93.39) por encima de SMA50 (88.07).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 12.8%.
  - RSI 46: zona neutral.
**MRNA** (score 79, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (230.72) por encima de SMA50 (218.29).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 22.2%.
  - RSI 51: zona neutral.
**NCLH** (score 76, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (17.82) por encima de SMA50 (16.42).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 9.1%.
  - RSI 53: zona neutral.
**TTWO** (score 76, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (220.75) por encima de SMA50 (210.05).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 18.4%.
  - RSI 56: zona neutral.
**EL** (score 75, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (109.31) por encima de SMA50 (104.07).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 13.1%.
  - RSI 59: zona neutral.
**ARES** (score 74, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (133.40) por encima de SMA50 (125.07).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 7.8%.
  - RSI 50: zona neutral.
**RCL** (score 73, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (321.11) por encima de SMA50 (296.05).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 7.2%.
  - RSI 47: zona neutral.
**CDW** (score 71, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (167.89) por encima de SMA50 (155.18).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 7.1%.
  - RSI 51: zona neutral.
**TKO** (score 71, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (192.66) por encima de SMA50 (183.90).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 8.4%.
  - RSI 54: zona neutral.
**BBY** (score 69, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (101.84) por encima de SMA50 (95.86).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 6.1%.
  - RSI 48: zona neutral.
**LOW** (score 68, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (228.99) por encima de SMA50 (207.19).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 7.5%.
  - RSI 58: zona neutral.
**GEN** (score 67, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (30.16) por encima de SMA50 (26.48).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 6.9%.
  - RSI 56: zona neutral.
**NDAQ** (score 67, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (107.86) por encima de SMA50 (101.22).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 7.8%.
  - RSI 60: zona neutral.
**DIS** (score 67, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (121.53) por encima de SMA50 (113.55).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 12.1%.
  - RSI 71: sobrecompra, riesgo de corrección.
**FERG** (score 66, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (252.10) por encima de SMA50 (236.27).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 4.6%.
  - RSI 47: zona neutral.
**CRL** (score 61, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (336.95) por encima de SMA50 (325.05).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 9.3%.
  - RSI 61: zona neutral.
**MAR** (score 54, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (420.64) por encima de SMA50 (394.31).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 1.3%.
  - RSI 49: zona neutral.
**ALL** (score 43, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (264.98) por encima de SMA50 (249.19).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -0.8%.
  - RSI 58: zona neutral.
**J** (score 36, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (153.64) por encima de SMA50 (147.20).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -4.3%.
  - RSI 43: zona neutral.
**TMO** (score 32, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (694.29) por encima de SMA50 (684.32).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 2.6%.
  - RSI 45: zona neutral.
**ISRG** (score 4, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (435.91) por encima de SMA50 (428.66).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -1.9%.
  - RSI 39: zona neutral.
**APTV** (score -48, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (38.58) por debajo de SMA50 (41.82).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -0.8%.
  - RSI 42: zona neutral.
**NWS** (score -48, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (29.21) por debajo de SMA50 (31.07).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -1.2%.
  - RSI 41: zona neutral.
**ADM** (score -50, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (68.56) por debajo de SMA50 (75.06).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -1.8%.
  - RSI 41: zona neutral.
**FCX** (score -50, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (54.74) por debajo de SMA50 (63.37).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -3.2%.
  - RSI 35: zona neutral.
**NWSA** (score -50, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (26.38) por debajo de SMA50 (28.20).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -1.6%.
  - RSI 41: zona neutral.
**NVDA** (score -50, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (161.75) por debajo de SMA50 (197.95).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -1.8%.
  - RSI 41: zona neutral.
**SKYD** (score -51, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (7.15) por debajo de SMA50 (8.02).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -6.6%.
  - RSI 19: sobreventa, posible rebote.
**BG** (score -53, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (94.55) por debajo de SMA50 (100.03).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -3.1%.
  - RSI 40: zona neutral.
**AMAT** (score -54, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (345.73) por debajo de SMA50 (410.25).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -3.9%.
  - RSI 37: zona neutral.
**COIN** (score -55, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (119.28) por debajo de SMA50 (152.69).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -6.1%.
  - RSI 27: sobreventa, posible rebote.
**LRCX** (score -55, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (207.86) por debajo de SMA50 (255.39).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -4.2%.
  - RSI 37: zona neutral.
**ORCL** (score -57, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (114.77) por debajo de SMA50 (126.77).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -5.9%.
  - RSI 33: zona neutral.
**TPL** (score -61, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (274.52) por debajo de SMA50 (314.46).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -4.6%.
  - RSI 46: zona neutral.
**ADI** (score -64, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (372.74) por debajo de SMA50 (392.66).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -7.1%.
  - RSI 39: zona neutral.
**SNDK** (score -68, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (123.36) por debajo de SMA50 (168.42).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -12.9%.
  - RSI 29: sobreventa, posible rebote.

---
_Generado automáticamente el 2026-12-02T20:07:20.942Z. Fuente de datos: Yahoo Finance (público, retrasado). No constituye asesoría financiera._
## Análisis cualitativo de cierre (agente con búsqueda web)

Las búsquedas web de hoy (2026-12-02) no devolvieron ningún artículo fechado hoy sobre el cierre de S&P 500/Nasdaq ni sobre los tickers del core (MSFT, JNJ, XOM, CVX); los resultados eran de fechas anteriores o sin fecha. Por eso no se atribuye ningún movimiento del día a una noticia concreta.

### Core (largo plazo)

- **JNJ**: J&J tiene agendado un Enterprise Business Review para el 8 de diciembre de 2026 (estrategia de largo plazo, con el CEO y el CFO). Es un catalizador próximo, no una noticia de hoy. Zacks reportó un 3T fuerte y guía 2026 elevada, lo que acompaña el caso alcista. El riesgo de litigios por talco sigue siendo un factor bajista conocido. El sellTrigger activo en research-notes (payout ratio sobre 100%) sigue vigente y no fue contradicho por nada de lo encontrado.
- **MSFT**: no se encontró noticia fechada de hoy. Una fuente sin fecha menciona una baja de Phillip Securities a Neutral (octubre 2026). El consenso de analistas sigue siendo Strong Buy, coherente con el veredicto POSITIVO de research-notes.

### Satellite (técnico)

Sin noticias relevantes verificadas para las posiciones abiertas ni para las señales destacadas.

### Fuentes

- [Johnson & Johnson to Host Enterprise Business Review](https://www.webull.com/news/15819963754491904)
- [J&J Stock Rallies More Than 10% in a Month (Zacks)](https://www.zacks.com/stock/news/3030408/jj-stock-rallies-more-than-10-in-a-month-time-to-buy-sell-or-hold)
- [Microsoft (MSFT) - StockAnalysis](https://stockanalysis.com/stocks/MSFT/)

⚠️ Este análisis cualitativo es generado por un agente con búsqueda web, no está validado por backtest, y sigue siendo parte de una simulación 100% educativa — no es asesoría financiera real.
