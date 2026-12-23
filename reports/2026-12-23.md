# Reporte diario de inversión (simulado) — 2026-12-23

> ⚠️ **Simulación educativa con dinero ficticio.** No es asesoría financiera real ni una recomendación de inversión. No constituye asesoría financiera.

## Resumen combinado (core + satellite)

- Capital inicial total: $1000.00
- Valor total hoy: **$975.35**
- P&L acumulado: $-24.65 (-2.46%)
- Core (70%, largo plazo): $696.99 (-0.43%) | Satellite (30%, técnico): $278.37 (-7.21%)

**Régimen de mercado: ALCISTA** (benchmark vs su SMA200) — _solo informativo, no bloquea trades del satellite: lo probamos como filtro y empeoró el resultado fuera de muestra (ver validación multi-régimen)._

## Panorama de riesgo macro (contexto, no predicción)

- **VIX**: 15.86 — CALMA (Dentro del rango histórico normal.) Variación 10d: -4.9 pts.
- **Curva de rendimientos (10 años vs 3 meses)**: +0.69 pts — normal (sin inversión).
- **Spread de crédito (proxy HYG vs LQD, 20d)**: 0.51 pts — normal.
- **Índice dólar (DXY)**: 106.37 (variación 10d: +1.72)

## 🏛️ Core — largo plazo, dividendos (70% del capital)

Comprado una sola vez, en partes iguales, en empresas de calidad con dividendo real. No se tradea con señales técnicas diarias — la lógica acá es "ser dueño y aguantar", no "adivinar el próximo movimiento".

| Ticker | Sector | Shares | Costo prom. | Precio actual | Valor total | % del sleeve | P&L no realizado | Último dividendo (de la empresa) | Cobrado este año | Cobrado desde el inicio |
|---|---|---|---|---|---|---|---|---|---|---|
| JNJ | Health Care | 0.270 | $259.61 | $255.57 | $68.91 | 9.9% | $-1.09 (-1.56%) | $1.3400/acción (2026-11-24) | $0.00 | $0.00 |
| PG | Consumer Staples | 0.442 | $158.20 | $175.03 | $77.45 | 11.1% | $7.45 (+10.64%) | $1.0890/acción (2026-10-23) | $0.00 | $0.00 |
| KO | Consumer Staples | 0.755 | $92.72 | $93.50 | $70.59 | 10.1% | $0.59 (+0.84%) | $0.5300/acción (2026-12-01) | $0.00 | $0.00 |
| XOM | Energy | 0.395 | $177.30 | $159.04 | $62.79 | 9.0% | $-7.21 (-10.30%) | $1.0700/acción (2026-11-16) | $0.00 | $0.00 |
| CVX | Energy | 0.311 | $224.78 | $208.16 | $64.82 | 9.3% | $-5.18 (-7.39%) | $1.7800/acción (2026-11-18) | $0.00 | $0.00 |
| JPM | Financials | 0.209 | $335.73 | $309.26 | $64.48 | 9.3% | $-5.52 (-7.88%) | $1.6500/acción (2026-10-06) | $0.00 | $0.00 |
| MSFT | Information Technology | 0.131 | $532.73 | $458.99 | $60.31 | 8.7% | $-9.69 (-13.84%) | $0.9800/acción (2026-11-19) | $0.00 | $0.00 |
| V | Financials | 0.172 | $406.96 | $440.66 | $75.80 | 10.9% | $5.80 (+8.28%) | $0.7800/acción (2026-11-10) | $0.00 | $0.00 |
| LMT | Industrials | 0.127 | $549.38 | $621.20 | $79.15 | 11.4% | $9.15 (+13.07%) | $3.6000/acción (2026-12-01) | $0.00 | $0.00 |
| TXN | Information Technology | 0.249 | $279.65 | $291.86 | $72.69 | 10.4% | $3.04 (+4.37%) | $1.5200/acción (2026-10-30) | $0.00 | $0.00 |

**Dividendos acumulados desde el inicio: $0.00**

## 🛰️ Satellite — técnico, corto/mediano plazo (30% del capital)

El motor multi-factor sobre el S&P 500 completo (SMA, momentum, RSI). ⚠️ Esta porción **no tiene edge validado fuera de muestra** — ver `GRADUATION_CRITERIA.md`. Es la parte de aprendizaje/experimentación, con riesgo acotado al 30% del capital.

| Ticker | Sector | Shares | Costo prom. | Precio actual | Valor total | % del sleeve | P&L no realizado |
|---|---|---|---|---|---|---|---|
| TMO | Health Care | 0.114 | $690.08 | $719.35 | $82.33 | 29.6% | $3.35 (+4.24%) |
| CRL | Health Care | 0.062 | $339.66 | $351.11 | $21.81 | 7.8% | $0.71 (+3.37%) |
| MAR | Consumer Discretionary | 0.027 | $396.80 | $399.23 | $10.63 | 3.8% | $0.06 (+0.61%) |
| J | Industrials | 0.327 | $154.68 | $145.76 | $47.63 | 17.1% | $-2.91 (-5.76%) |
| ALL | Financials | 0.038 | $268.70 | $260.78 | $9.84 | 3.5% | $-0.30 (-2.95%) |
| CVNA | Consumer Discretionary | 0.566 | $76.03 | $81.86 | $46.36 | 16.7% | $3.30 (+7.66%) |
| NCLH | Consumer Discretionary | 1.385 | $18.98 | $18.48 | $25.59 | 9.2% | $-0.70 (-2.66%) |
| APP | Communication Services | 0.023 | $439.25 | $496.13 | $11.49 | 4.1% | $1.32 (+12.95%) |

### Concentración y correlación (informativo)

- Posiciones: 8 · N efectivo por peso (1/HHI): **5.16**
- Correlación promedio entre posiciones (retornos diarios, últimas 60 ruedas): **0.21** → N efectivo ajustado por correlación: **2.75**
- Por sector: Health Care 41% · Consumer Discretionary 32% · Industrials 19% · Communication Services 4% · Financials 4%

_Solo mide el riesgo; no cambia decisiones. Un tope sectorial y otras formas de diversificar ya se probaron y empeoraron el resultado fuera de muestra (ver `GRADUATION_CRITERIA.md`)._

### Movimientos ejecutados hoy

_No se ejecutaron movimientos hoy._

### Señales destacadas (top 15 + posiciones abiertas, de 503 tickers evaluados)

| Ticker | Sector | Score | Señal | Precio | Motivo principal |
|---|---|---|---|---|---|
| MPWR | Information Technology | 71 | BUY | $1430.30 | Tendencia de corto plazo alcista: SMA20 (1358.38) por encima de SMA50 (1304.33). |
| MOS | Materials | 70 | BUY | $22.39 | Tendencia de corto plazo alcista: SMA20 (20.98) por encima de SMA50 (20.12). |
| APP | Communication Services | 67 | BUY | $496.13 | Tendencia de corto plazo alcista: SMA20 (429.99) por encima de SMA50 (361.87). |
| GNRC | Industrials | 67 | BUY | $223.42 | Tendencia de corto plazo alcista: SMA20 (218.09) por encima de SMA50 (203.92). |
| HWM | Industrials | 64 | BUY | $247.69 | Tendencia de corto plazo alcista: SMA20 (230.14) por encima de SMA50 (218.69). |
| ANET | Information Technology | 61 | BUY | $230.79 | Tendencia de corto plazo alcista: SMA20 (196.49) por encima de SMA50 (188.11). |
| CSCO | Information Technology | 60 | HOLD | $131.61 | Tendencia de corto plazo alcista: SMA20 (113.19) por encima de SMA50 (106.97). |
| COHR | Information Technology | 60 | BUY | $259.36 | Tendencia de corto plazo alcista: SMA20 (249.59) por encima de SMA50 (232.53). |
| FTNT | Information Technology | 58 | BUY | $197.95 | Tendencia de corto plazo alcista: SMA20 (166.86) por encima de SMA50 (155.46). |
| NCLH | Consumer Discretionary | 58 | BUY | $18.48 | Tendencia de corto plazo alcista: SMA20 (18.36) por encima de SMA50 (17.45). |
| TKO | Communication Services | 58 | BUY | $224.23 | Tendencia de corto plazo alcista: SMA20 (208.37) por encima de SMA50 (193.02). |
| CVNA | Consumer Discretionary | 55 | BUY | $81.86 | Tendencia de corto plazo alcista: SMA20 (74.80) por encima de SMA50 (69.72). |
| MSI | Information Technology | 55 | BUY | $565.61 | Tendencia de corto plazo alcista: SMA20 (550.57) por encima de SMA50 (517.94). |
| GE | Industrials | 54 | BUY | $355.29 | Tendencia de corto plazo alcista: SMA20 (335.02) por encima de SMA50 (322.83). |
| CASY | Consumer Staples | 53 | BUY | $791.50 | Tendencia de corto plazo alcista: SMA20 (731.06) por encima de SMA50 (705.51). |
| CRL | Health Care | 32 | HOLD | $351.11 | Tendencia de corto plazo alcista: SMA20 (341.67) por encima de SMA50 (337.62). |
| ALL | Financials | 14 | HOLD | $260.78 | Tendencia de corto plazo alcista: SMA20 (260.72) por encima de SMA50 (258.23). |
| MAR | Consumer Discretionary | 12 | HOLD | $399.23 | Tendencia de corto plazo alcista: SMA20 (415.20) por encima de SMA50 (409.69). |
| TMO | Health Care | 11 | HOLD | $719.35 | Tendencia de corto plazo alcista: SMA20 (694.46) por encima de SMA50 (692.60). |
| J | Industrials | -4 | HOLD | $145.76 | Tendencia de corto plazo bajista: SMA20 (148.40) por debajo de SMA50 (149.85). |
| NWSA | Communication Services | -59 | SELL | $26.58 | Tendencia de corto plazo bajista: SMA20 (26.14) por debajo de SMA50 (27.49). |
| SNDK | Information Technology | -59 | SELL | $86.49 | Tendencia de corto plazo bajista: SMA20 (89.34) por debajo de SMA50 (117.09). |
| CDNS | Information Technology | -60 | SELL | $275.94 | Tendencia de corto plazo bajista: SMA20 (304.35) por debajo de SMA50 (315.03). |
| LRCX | Information Technology | -60 | SELL | $179.35 | Tendencia de corto plazo bajista: SMA20 (190.66) por debajo de SMA50 (216.97). |
| LEN | Consumer Discretionary | -60 | SELL | $62.86 | Tendencia de corto plazo bajista: SMA20 (75.72) por debajo de SMA50 (80.33). |
| NVR | Consumer Discretionary | -60 | SELL | $4812.42 | Tendencia de corto plazo bajista: SMA20 (5419.62) por debajo de SMA50 (5715.74). |
| CRM | Information Technology | -60 | SELL | $153.88 | Tendencia de corto plazo bajista: SMA20 (175.25) por debajo de SMA50 (204.12). |
| AMAT | Information Technology | -61 | SELL | $298.85 | Tendencia de corto plazo bajista: SMA20 (317.80) por debajo de SMA50 (355.78). |
| LYB | Materials | -61 | SELL | $46.77 | Tendencia de corto plazo bajista: SMA20 (51.58) por debajo de SMA50 (57.89). |
| ADBE | Information Technology | -62 | SELL | $204.47 | Tendencia de corto plazo bajista: SMA20 (214.15) por debajo de SMA50 (232.03). |
| DOW | Materials | -62 | SELL | $25.73 | Tendencia de corto plazo bajista: SMA20 (27.60) por debajo de SMA50 (29.82). |
| EXPE | Consumer Discretionary | -64 | SELL | $233.25 | Tendencia de corto plazo bajista: SMA20 (244.93) por debajo de SMA50 (261.29). |
| PFG | Financials | -64 | SELL | $97.75 | Tendencia de corto plazo bajista: SMA20 (102.39) por debajo de SMA50 (106.97). |
| EBAY | Consumer Discretionary | -65 | SELL | $98.74 | Tendencia de corto plazo bajista: SMA20 (105.90) por debajo de SMA50 (114.38). |
| NOW | Information Technology | -65 | SELL | $78.48 | Tendencia de corto plazo bajista: SMA20 (83.81) por debajo de SMA50 (105.49). |

#### Detalle de razonamiento (señales destacadas)

**MPWR** (score 71, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (1358.38) por encima de SMA50 (1304.33).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 10.1%.
  - RSI 53: zona neutral.
**MOS** (score 70, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (20.98) por encima de SMA50 (20.12).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 11.1%.
  - RSI 57: zona neutral.
**APP** (score 67, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (429.99) por encima de SMA50 (361.87).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 14.5%.
  - RSI 71: sobrecompra, riesgo de corrección.
**GNRC** (score 67, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (218.09) por encima de SMA50 (203.92).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 5.0%.
  - RSI 47: zona neutral.
**HWM** (score 64, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (230.14) por encima de SMA50 (218.69).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 8.2%.
  - RSI 68: zona neutral.
**ANET** (score 61, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (196.49) por encima de SMA50 (188.11).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 19.2%.
  - RSI 74: sobrecompra, riesgo de corrección.
**CSCO** (score 60, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (113.19) por encima de SMA50 (106.97).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 12.5%.
  - RSI 87: sobrecompra, riesgo de corrección.
  - Compra bloqueada por sobrecompra extrema (RSI 87 >= 80): se espera una corrección antes de entrar.
**COHR** (score 60, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (249.59) por encima de SMA50 (232.53).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: 12.5%.
  - RSI 50: zona neutral.
**FTNT** (score 58, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (166.86) por encima de SMA50 (155.46).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 7.3%.
  - RSI 74: sobrecompra, riesgo de corrección.
**NCLH** (score 58, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (18.36) por encima de SMA50 (17.45).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 1.8%.
  - RSI 45: zona neutral.
**TKO** (score 58, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (208.37) por encima de SMA50 (193.02).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 6.6%.
  - RSI 70: sobrecompra, riesgo de corrección.
**CVNA** (score 55, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (74.80) por encima de SMA50 (69.72).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 5.6%.
  - RSI 70: sobrecompra, riesgo de corrección.
**MSI** (score 55, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (550.57) por encima de SMA50 (517.94).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 2.5%.
  - RSI 55: zona neutral.
**GE** (score 54, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (335.02) por encima de SMA50 (322.83).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 6.1%.
  - RSI 58: zona neutral.
**CASY** (score 53, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (731.06) por encima de SMA50 (705.51).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 9.9%.
  - RSI 77: sobrecompra, riesgo de corrección.
**CRL** (score 32, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (341.67) por encima de SMA50 (337.62).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 2.8%.
  - RSI 43: zona neutral.
**ALL** (score 14, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (260.72) por encima de SMA50 (258.23).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -2.2%.
  - RSI 45: zona neutral.
**MAR** (score 12, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (415.20) por encima de SMA50 (409.69).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -7.6%.
  - RSI 27: sobreventa, posible rebote.
**TMO** (score 11, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (694.46) por encima de SMA50 (692.60).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 0.8%.
  - RSI 56: zona neutral.
**J** (score -4, señal HOLD)
  - Tendencia de corto plazo bajista: SMA20 (148.40) por debajo de SMA50 (149.85).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -4.5%.
  - RSI 38: zona neutral.
**NWSA** (score -59, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (26.14) por debajo de SMA50 (27.49).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -1.8%.
  - RSI 58: zona neutral.
**SNDK** (score -59, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (89.34) por debajo de SMA50 (117.09).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -3.5%.
  - RSI 47: zona neutral.
**CDNS** (score -60, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (304.35) por debajo de SMA50 (315.03).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -10.1%.
  - RSI 39: zona neutral.
**LRCX** (score -60, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (190.66) por debajo de SMA50 (216.97).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -5.1%.
  - RSI 41: zona neutral.
**LEN** (score -60, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (75.72) por debajo de SMA50 (80.33).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -17.6%.
  - RSI 15: sobreventa, posible rebote.
**NVR** (score -60, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (5419.62) por debajo de SMA50 (5715.74).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -11.7%.
  - RSI 17: sobreventa, posible rebote.
**CRM** (score -60, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (175.25) por debajo de SMA50 (204.12).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -15.9%.
  - RSI 12: sobreventa, posible rebote.
**AMAT** (score -61, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (317.80) por debajo de SMA50 (355.78).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -5.5%.
  - RSI 41: zona neutral.
**LYB** (score -61, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (51.58) por debajo de SMA50 (57.89).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -11.8%.
  - RSI 19: sobreventa, posible rebote.
**ADBE** (score -62, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (214.15) por debajo de SMA50 (232.03).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -7.3%.
  - RSI 34: zona neutral.
**DOW** (score -62, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (27.60) por debajo de SMA50 (29.82).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -9.3%.
  - RSI 23: sobreventa, posible rebote.
**EXPE** (score -64, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (244.93) por debajo de SMA50 (261.29).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -7.4%.
  - RSI 37: zona neutral.
**PFG** (score -64, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (102.39) por debajo de SMA50 (106.97).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -9.8%.
  - RSI 34: zona neutral.
**EBAY** (score -65, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (105.90) por debajo de SMA50 (114.38).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -8.7%.
  - RSI 32: zona neutral.
**NOW** (score -65, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (83.81) por debajo de SMA50 (105.49).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -8.9%.
  - RSI 30: zona neutral.

---
_Generado automáticamente el 2026-12-23T20:01:53.482Z. Fuente de datos: Yahoo Finance (público, retrasado). No constituye asesoría financiera._
## Análisis cualitativo de cierre (agente con búsqueda web)

Cierre del 23-dic: no encontré el cierre final confirmado; la cobertura intradía mostraba S&P 500 y Nasdaq en leve alza (~+0.3-0.5%) pese a un PCE de noviembre más caliente de lo esperado (headline 3.8%, core 3.4%), con ~85% de probabilidad de suba de tasas en enero. Nvidia rebotó ~3% tras caer más de 4% el martes, cuando los semiconductores se desplomaron (SOX -4.57%, S&P 500 -0.42% el 22-dic).

### Core (largo plazo)

- **JNJ** ($255.57): Stifel bajó su objetivo a $252 (Hold) por dilución de EPS tras la compra de Ollin Biosciences; Guggenheim mantiene Buy ($281). La acción retrocedió desde ~$275 a fines de noviembre. Coincide con el gatillo de venta de research-notes (payout ratio >100% haría insostenible el dividendo): refuerza el flanco bajista, aunque no cambia el caso de largo plazo por sí solo. Esto disparó la alerta por email de hoy.
- **MSFT** ($458.99): cerca de $459 tras un rebote de cuatro días; el debate sobre el gasto en IA y el riesgo OpenAI/Azure sigue pesando (-19% vs el máximo de nov.), pero JPMorgan la sumó a sus favoritas por barata y Citi fijó objetivo $650. Consistente con el caso alcista (P/E futuro 18.9, 55 recomendaciones de compra) y con el riesgo de ventas de insiders ya señalado.
- **XOM / CVX** ($159.04 / $208.16): el petróleo subió el 22-dic por ataques en el estrecho de Ormuz (WTI ~$84, Brent ~$93); ambas están ~12-15% bajo sus máximos de octubre tras una fuerte caída el 12-dic. Apoya el caso alcista (objetivos de analistas por encima del precio), con alta dependencia del crudo.

### Satellite (técnico)

- Sin noticias específicas relevantes encontradas para los tickers de "Señales destacadas" (MPWR, MOS, APP, GNRC, HWM, ANET, etc.). Sin trades hoy. El tono de mercado de semiconductores débil el 22-dic es un riesgo para las posiciones tech del ranking técnico.

### Fuentes

- [Stock market today: Dow, S&P 500, Nasdaq edge higher as PCE inflation data comes in hotter-than-expected](https://finance.yahoo.com/markets/live/stock-market-today-wednesday-december-23-dow-sp-500-nasdaq-090642629.html)
- [PCE inflation: Prices rose 3.8% last month, cementing January rate hike odds](https://finance.yahoo.com/economy/policy/article/pce-inflation-prices-rose-38-last-month-cementing-january-rate-hike-odds-135002930.html)
- [S&P 500 falls 0.42% to 7,318.07 as semiconductor index drops 4.57%](https://ceoeconomy.com/article/nyse-market-close-2026-12-22)
- [Johnson & Johnson price target cut to $252.00 by Stifel Nicolaus](https://www.defenseworld.net/2026/12/23/johnson-johnson-nysejnj-price-target-cut-to-252-00-by-analysts-at-stifel-nicolaus.html)
- [Microsoft MSFT Extends Four-Day Rally to $459 as AI Spending Debate Intensifies](https://www.fxleaders.com/news/2026/12/23/microsoft-msft-extends-four-day-rally-to-459-as-ai-spending-debate-intensifies/)
- [Chevron (CVX) and Exxon (XOM) Add $19B as Oil Jumps 3.6%](https://fourweekmba.com/ai-chevron-cvx-exxon-xom-add-19-billion-as-oil-jumps-hormuz-attacks/)

⚠️ Este análisis cualitativo es generado por un agente con búsqueda web, no está validado por backtest, y sigue siendo parte de una simulación 100% educativa — no es asesoría financiera real.
