# Reporte diario de inversión (simulado) — 2026-12-03

> ⚠️ **Simulación educativa con dinero ficticio.** No es asesoría financiera real ni una recomendación de inversión. No constituye asesoría financiera.

## Resumen combinado (core + satellite)

- Capital inicial total: $1000.00
- Valor total hoy: **$983.56**
- P&L acumulado: $-16.44 (-1.64%)
- Core (70%, largo plazo): $704.17 (+0.60%) | Satellite (30%, técnico): $279.39 (-6.87%)

**Régimen de mercado: ALCISTA** (benchmark vs su SMA200) — _solo informativo, no bloquea trades del satellite: lo probamos como filtro y empeoró el resultado fuera de muestra (ver validación multi-régimen)._

## Panorama de riesgo macro (contexto, no predicción)

- **VIX**: 19.03 — CALMA (Dentro del rango histórico normal.) Variación 10d: -16.9 pts.
- **Curva de rendimientos (10 años vs 3 meses)**: +0.85 pts — normal (sin inversión).
- **Spread de crédito (proxy HYG vs LQD, 20d)**: -0.12 pts — normal.
- **Índice dólar (DXY)**: 105.00 (variación 10d: +1.10)

## 🏛️ Core — largo plazo, dividendos (70% del capital)

Comprado una sola vez, en partes iguales, en empresas de calidad con dividendo real. No se tradea con señales técnicas diarias — la lógica acá es "ser dueño y aguantar", no "adivinar el próximo movimiento".

| Ticker | Sector | Shares | Costo prom. | Precio actual | Valor total | % del sleeve | P&L no realizado | Último dividendo (de la empresa) | Cobrado este año | Cobrado desde el inicio |
|---|---|---|---|---|---|---|---|---|---|---|
| JNJ | Health Care | 0.270 | $259.61 | $263.77 | $71.12 | 10.1% | $1.12 (+1.60%) | $1.3400/acción (2026-11-24) | $0.00 | $0.00 |
| PG | Consumer Staples | 0.442 | $158.20 | $174.78 | $77.34 | 11.0% | $7.34 (+10.48%) | $1.0890/acción (2026-10-23) | $0.00 | $0.00 |
| KO | Consumer Staples | 0.755 | $92.72 | $94.89 | $71.64 | 10.2% | $1.64 (+2.34%) | $0.5300/acción (2026-12-01) | $0.00 | $0.00 |
| XOM | Energy | 0.395 | $177.30 | $161.74 | $63.85 | 9.1% | $-6.15 (-8.78%) | $1.0700/acción (2026-11-16) | $0.00 | $0.00 |
| CVX | Energy | 0.311 | $224.78 | $212.99 | $66.33 | 9.4% | $-3.67 (-5.24%) | $1.7800/acción (2026-11-18) | $0.00 | $0.00 |
| JPM | Financials | 0.209 | $335.73 | $320.73 | $66.87 | 9.5% | $-3.13 (-4.47%) | $1.6500/acción (2026-10-06) | $0.00 | $0.00 |
| MSFT | Information Technology | 0.131 | $532.73 | $467.70 | $61.46 | 8.7% | $-8.54 (-12.21%) | $0.9800/acción (2026-11-19) | $0.00 | $0.00 |
| V | Financials | 0.172 | $406.96 | $428.82 | $73.76 | 10.5% | $3.76 (+5.37%) | $0.7800/acción (2026-11-10) | $0.00 | $0.00 |
| LMT | Industrials | 0.127 | $549.38 | $619.81 | $78.97 | 11.2% | $8.97 (+12.82%) | $3.6000/acción (2026-12-01) | $0.00 | $0.00 |
| TXN | Information Technology | 0.249 | $279.65 | $292.42 | $72.83 | 10.3% | $3.18 (+4.56%) | $1.5200/acción (2026-10-30) | $0.00 | $0.00 |

**Dividendos acumulados desde el inicio: $0.00**

## 🛰️ Satellite — técnico, corto/mediano plazo (30% del capital)

El motor multi-factor sobre el S&P 500 completo (SMA, momentum, RSI). ⚠️ Esta porción **no tiene edge validado fuera de muestra** — ver `GRADUATION_CRITERIA.md`. Es la parte de aprendizaje/experimentación, con riesgo acotado al 30% del capital.

| Ticker | Sector | Shares | Costo prom. | Precio actual | Valor total | % del sleeve | P&L no realizado |
|---|---|---|---|---|---|---|---|
| ISRG | Health Care | 0.221 | $438.48 | $417.26 | $92.34 | 33.1% | $-4.70 (-4.84%) |
| TMO | Health Care | 0.114 | $690.08 | $694.83 | $79.53 | 28.5% | $0.54 (+0.69%) |
| CRL | Health Care | 0.062 | $339.66 | $358.00 | $22.24 | 8.0% | $1.14 (+5.40%) |
| MAR | Consumer Discretionary | 0.027 | $396.80 | $427.08 | $11.37 | 4.1% | $0.81 (+7.63%) |
| J | Industrials | 0.327 | $154.68 | $154.75 | $50.57 | 18.1% | $0.02 (+0.05%) |
| ALL | Financials | 0.038 | $268.70 | $261.49 | $9.86 | 3.5% | $-0.27 (-2.68%) |

### Concentración y correlación (informativo)

- Posiciones: 6 · N efectivo por peso (1/HHI): **3.90**
- Correlación promedio entre posiciones (retornos diarios, últimas 60 ruedas): **0.16** → N efectivo ajustado por correlación: **2.64**
- Por sector: Health Care 73% · Industrials 19% · Consumer Discretionary 4% · Financials 4%

_Solo mide el riesgo; no cambia decisiones. Un tope sectorial y otras formas de diversificar ya se probaron y empeoraron el resultado fuera de muestra (ver `GRADUATION_CRITERIA.md`)._

### Movimientos ejecutados hoy

_No se ejecutaron movimientos hoy._

### Señales destacadas (top 15 + posiciones abiertas, de 503 tickers evaluados)

| Ticker | Sector | Score | Señal | Precio | Motivo principal |
|---|---|---|---|---|---|
| ACN | Information Technology | 78 | BUY | $248.41 | Tendencia de corto plazo alcista: SMA20 (241.68) por encima de SMA50 (228.98). |
| MRNA | Health Care | 75 | BUY | $242.99 | Tendencia de corto plazo alcista: SMA20 (229.95) por encima de SMA50 (219.51). |
| GPN | Financials | 74 | BUY | $95.00 | Tendencia de corto plazo alcista: SMA20 (93.29) por encima de SMA50 (88.27). |
| EL | Consumer Staples | 73 | BUY | $116.60 | Tendencia de corto plazo alcista: SMA20 (109.56) por encima de SMA50 (104.43). |
| CDW | Information Technology | 71 | BUY | $182.36 | Tendencia de corto plazo alcista: SMA20 (168.57) por encima de SMA50 (155.91). |
| ARES | Financials | 69 | BUY | $138.21 | Tendencia de corto plazo alcista: SMA20 (133.45) por encima de SMA50 (125.39). |
| TTWO | Communication Services | 68 | BUY | $230.62 | Tendencia de corto plazo alcista: SMA20 (221.78) por encima de SMA50 (210.51). |
| AMGN | Health Care | 67 | BUY | $478.27 | Tendencia de corto plazo alcista: SMA20 (461.08) por encima de SMA50 (441.42). |
| NXPI | Information Technology | 67 | BUY | $283.30 | Tendencia de corto plazo alcista: SMA20 (256.25) por encima de SMA50 (246.88). |
| NCLH | Consumer Discretionary | 66 | BUY | $19.27 | Tendencia de corto plazo alcista: SMA20 (17.85) por encima de SMA50 (16.52). |
| DD | Industrials | 65 | BUY | $159.65 | Tendencia de corto plazo alcista: SMA20 (152.26) por encima de SMA50 (141.11). |
| BIIB | Health Care | 64 | BUY | $303.06 | Tendencia de corto plazo alcista: SMA20 (256.95) por encima de SMA50 (244.32). |
| IR | Industrials | 64 | BUY | $88.42 | Tendencia de corto plazo alcista: SMA20 (84.17) por encima de SMA50 (80.33). |
| TKO | Communication Services | 64 | BUY | $203.15 | Tendencia de corto plazo alcista: SMA20 (193.15) por encima de SMA50 (184.19). |
| SPGI | Financials | 63 | BUY | $460.75 | Tendencia de corto plazo alcista: SMA20 (461.05) por encima de SMA50 (438.94). |
| CRL | Health Care | 56 | BUY | $358.00 | Tendencia de corto plazo alcista: SMA20 (338.51) por encima de SMA50 (326.66). |
| MAR | Consumer Discretionary | 50 | BUY | $427.08 | Tendencia de corto plazo alcista: SMA20 (420.77) por encima de SMA50 (395.83). |
| ALL | Financials | 49 | BUY | $261.49 | Tendencia de corto plazo alcista: SMA20 (264.60) por encima de SMA50 (249.90). |
| J | Industrials | 40 | BUY | $154.75 | Tendencia de corto plazo alcista: SMA20 (153.39) por encima de SMA50 (147.48). |
| TMO | Health Care | 22 | HOLD | $694.83 | Tendencia de corto plazo alcista: SMA20 (693.63) por encima de SMA50 (684.87). |
| ISRG | Health Care | 0 | HOLD | $417.26 | Tendencia de corto plazo alcista: SMA20 (432.58) por encima de SMA50 (429.01). |
| BG | Consumer Staples | -48 | SELL | $91.89 | Tendencia de corto plazo bajista: SMA20 (94.33) por debajo de SMA50 (99.66). |
| LRCX | Information Technology | -48 | SELL | $209.49 | Tendencia de corto plazo bajista: SMA20 (206.83) por debajo de SMA50 (252.99). |
| WSM | Consumer Discretionary | -48 | SELL | $193.58 | Tendencia de corto plazo bajista: SMA20 (231.96) por debajo de SMA50 (239.70). |
| NVDA | Information Technology | -49 | SELL | $149.07 | Tendencia de corto plazo bajista: SMA20 (158.91) por debajo de SMA50 (196.09). |
| FIS | Financials | -51 | SELL | $26.00 | Tendencia de corto plazo bajista: SMA20 (27.70) por debajo de SMA50 (32.30). |
| NWSA | Communication Services | -51 | SELL | $25.74 | Tendencia de corto plazo bajista: SMA20 (26.14) por debajo de SMA50 (28.15). |
| SNDK | Information Technology | -51 | SELL | $100.72 | Tendencia de corto plazo bajista: SMA20 (123.86) por debajo de SMA50 (168.62). |
| CRM | Information Technology | -51 | SELL | $180.51 | Tendencia de corto plazo bajista: SMA20 (200.83) por debajo de SMA50 (221.31). |
| NWS | Communication Services | -52 | SELL | $28.76 | Tendencia de corto plazo bajista: SMA20 (28.98) por debajo de SMA50 (31.02). |
| AMAT | Information Technology | -53 | SELL | $342.68 | Tendencia de corto plazo bajista: SMA20 (344.22) por debajo de SMA50 (407.55). |
| APTV | Consumer Discretionary | -54 | SELL | $37.71 | Tendencia de corto plazo bajista: SMA20 (38.28) por debajo de SMA50 (41.66). |
| ORCL | Information Technology | -56 | SELL | $107.85 | Tendencia de corto plazo bajista: SMA20 (113.93) por debajo de SMA50 (126.03). |
| ADI | Information Technology | -60 | SELL | $361.35 | Tendencia de corto plazo bajista: SMA20 (370.25) por debajo de SMA50 (392.08). |
| TPL | Energy | -60 | SELL | $272.83 | Tendencia de corto plazo bajista: SMA20 (273.82) por debajo de SMA50 (313.22). |
| COIN | Financials | -65 | SELL | $96.16 | Tendencia de corto plazo bajista: SMA20 (116.51) por debajo de SMA50 (150.66). |

#### Detalle de razonamiento (señales destacadas)

**ACN** (score 78, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (241.68) por encima de SMA50 (228.98).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 9.2%.
  - RSI 49: zona neutral.
**MRNA** (score 75, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (229.95) por encima de SMA50 (219.51).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 23.5%.
  - RSI 54: zona neutral.
**GPN** (score 74, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (93.29) por encima de SMA50 (88.27).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 11.0%.
  - RSI 60: zona neutral.
**EL** (score 73, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (109.56) por encima de SMA50 (104.43).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 12.4%.
  - RSI 60: zona neutral.
**CDW** (score 71, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (168.57) por encima de SMA50 (155.91).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 8.3%.
  - RSI 57: zona neutral.
**ARES** (score 69, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (133.45) por encima de SMA50 (125.39).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 8.0%.
  - RSI 58: zona neutral.
**TTWO** (score 68, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (221.78) por encima de SMA50 (210.51).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 6.5%.
  - RSI 52: zona neutral.
**AMGN** (score 67, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (461.08) por encima de SMA50 (441.42).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 8.4%.
  - RSI 57: zona neutral.
**NXPI** (score 67, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (256.25) por encima de SMA50 (246.88).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 12.2%.
  - RSI 56: zona neutral.
**NCLH** (score 66, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (17.85) por encima de SMA50 (16.52).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 7.1%.
  - RSI 59: zona neutral.
**DD** (score 65, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (152.26) por encima de SMA50 (141.11).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 6.7%.
  - RSI 59: zona neutral.
**BIIB** (score 64, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (256.95) por encima de SMA50 (244.32).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 20.5%.
  - RSI 77: sobrecompra, riesgo de corrección.
**IR** (score 64, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (84.17) por encima de SMA50 (80.33).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 7.0%.
  - RSI 59: zona neutral.
**TKO** (score 64, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (193.15) por encima de SMA50 (184.19).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 6.8%.
  - RSI 59: zona neutral.
**SPGI** (score 63, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (461.05) por encima de SMA50 (438.94).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 3.4%.
  - RSI 46: zona neutral.
**CRL** (score 56, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (338.51) por encima de SMA50 (326.66).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 7.4%.
  - RSI 59: zona neutral.
**MAR** (score 50, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (420.77) por encima de SMA50 (395.83).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 0.4%.
  - RSI 53: zona neutral.
**ALL** (score 49, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (264.60) por encima de SMA50 (249.90).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -1.5%.
  - RSI 44: zona neutral.
**J** (score 40, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (153.39) por encima de SMA50 (147.48).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -1.6%.
  - RSI 45: zona neutral.
**TMO** (score 22, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (693.63) por encima de SMA50 (684.87).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 0.3%.
  - RSI 48: zona neutral.
**ISRG** (score 0, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (432.58) por encima de SMA50 (429.01).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -0.9%.
  - RSI 40: zona neutral.
**BG** (score -48, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (94.33) por debajo de SMA50 (99.66).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -1.4%.
  - RSI 39: zona neutral.
**LRCX** (score -48, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (206.83) por debajo de SMA50 (252.99).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -0.9%.
  - RSI 42: zona neutral.
**WSM** (score -48, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (231.96) por debajo de SMA50 (239.70).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -25.6%.
  - RSI 20: sobreventa, posible rebote.
**NVDA** (score -49, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (158.91) por debajo de SMA50 (196.09).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -1.1%.
  - RSI 42: zona neutral.
**FIS** (score -51, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (27.70) por debajo de SMA50 (32.30).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -2.7%.
  - RSI 38: zona neutral.
**NWSA** (score -51, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (26.14) por debajo de SMA50 (28.15).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -1.5%.
  - RSI 44: zona neutral.
**SNDK** (score -51, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (123.86) por debajo de SMA50 (168.62).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -3.5%.
  - RSI 35: zona neutral.
**CRM** (score -51, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (200.83) por debajo de SMA50 (221.31).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -5.2%.
  - RSI 25: sobreventa, posible rebote.
**NWS** (score -52, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (28.98) por debajo de SMA50 (31.02).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -1.4%.
  - RSI 46: zona neutral.
**AMAT** (score -53, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (344.22) por debajo de SMA50 (407.55).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -2.6%.
  - RSI 42: zona neutral.
**APTV** (score -54, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (38.28) por debajo de SMA50 (41.66).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -2.3%.
  - RSI 45: zona neutral.
**ORCL** (score -56, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (113.93) por debajo de SMA50 (126.03).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -5.3%.
  - RSI 34: zona neutral.
**ADI** (score -60, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (370.25) por debajo de SMA50 (392.08).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -5.4%.
  - RSI 40: zona neutral.
**TPL** (score -60, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (273.82) por debajo de SMA50 (313.22).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -4.4%.
  - RSI 45: zona neutral.
**COIN** (score -65, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (116.51) por debajo de SMA50 (150.66).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -13.0%.
  - RSI 25: sobreventa, posible rebote.

---
_Generado automáticamente el 2026-12-03T20:07:21.741Z. Fuente de datos: Yahoo Finance (público, retrasado). No constituye asesoría financiera._
## Análisis cualitativo de cierre (agente con búsqueda web)

Las búsquedas web no devolvieron cobertura del cierre del 2026-12-03 (los resultados más recientes eran de agosto de 2026 o anteriores), así que no se puede atribuir el movimiento del día a una noticia concreta. Con datos propios: el portfolio combinado cerró en $983.56 (aprox. -0.5% en el día; core -0.23%, satellite -0.60%) con VIX en 19.03 (calma) y régimen ALCISTA.

### Core (largo plazo)

- **JNJ**: no se encontró noticia de hoy. Lo último verificable es el dividendo del 4T 2026 de $1.34/acción (anunciado 2026-10-13), que es parte de una racha de 64 años de aumentos. Esto es coherente con el caso de dividendo, pero no resuelve el gatillo de venta de research-notes (payout ratio sobre 100%), que sigue vigente y motivó el email de alerta de hoy.

### Satellite (técnico)

Sin noticias relevantes encontradas para las posiciones del satellite ni para las señales destacadas. No hubo trades hoy.

### Fuentes

- [Johnson & Johnson Announces Quarterly Dividend for Fourth Quarter 2026](https://www.jnj.com/media-center/press-releases/johnson-johnson-announces-quarterly-dividend-for-fourth-quarter-2026)
- [Johnson & Johnson Announces 64th Consecutive Year of Dividend Increase](https://www.nasdaq.com/press-release/johnson-johnson-announces-64th-consecutive-year-dividend-increase-raises-quarterly)

⚠️ Este análisis cualitativo es generado por un agente con búsqueda web, no está validado por backtest, y sigue siendo parte de una simulación 100% educativa — no es asesoría financiera real.
