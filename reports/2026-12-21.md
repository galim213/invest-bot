# Reporte diario de inversión (simulado) — 2026-12-21

> ⚠️ **Simulación educativa con dinero ficticio.** No es asesoría financiera real ni una recomendación de inversión. No constituye asesoría financiera.

## Resumen combinado (core + satellite)

- Capital inicial total: $1000.00
- Valor total hoy: **$970.50**
- P&L acumulado: $-29.50 (-2.95%)
- Core (70%, largo plazo): $691.07 (-1.28%) | Satellite (30%, técnico): $279.43 (-6.86%)

**Régimen de mercado: BAJISTA** (benchmark vs su SMA200) — _solo informativo, no bloquea trades del satellite: lo probamos como filtro y empeoró el resultado fuera de muestra (ver validación multi-régimen)._

## Panorama de riesgo macro (contexto, no predicción)

- **VIX**: 17.09 — CALMA (Dentro del rango histórico normal.) Variación 10d: -4.7 pts.
- **Curva de rendimientos (10 años vs 3 meses)**: +0.70 pts — normal (sin inversión).
- **Spread de crédito (proxy HYG vs LQD, 20d)**: 0.35 pts — normal.
- **Índice dólar (DXY)**: 106.16 (variación 10d: +1.42)

## 🏛️ Core — largo plazo, dividendos (70% del capital)

Comprado una sola vez, en partes iguales, en empresas de calidad con dividendo real. No se tradea con señales técnicas diarias — la lógica acá es "ser dueño y aguantar", no "adivinar el próximo movimiento".

| Ticker | Sector | Shares | Costo prom. | Precio actual | Valor total | % del sleeve | P&L no realizado | Último dividendo (de la empresa) | Cobrado este año | Cobrado desde el inicio |
|---|---|---|---|---|---|---|---|---|---|---|
| JNJ | Health Care | 0.270 | $259.61 | $254.05 | $68.50 | 9.9% | $-1.50 (-2.14%) | $1.3400/acción (2026-11-24) | $0.00 | $0.00 |
| PG | Consumer Staples | 0.442 | $158.20 | $173.97 | $76.98 | 11.1% | $6.98 (+9.97%) | $1.0890/acción (2026-10-23) | $0.00 | $0.00 |
| KO | Consumer Staples | 0.755 | $92.72 | $93.04 | $70.23 | 10.2% | $0.23 (+0.33%) | $0.5300/acción (2026-12-01) | $0.00 | $0.00 |
| XOM | Energy | 0.395 | $177.30 | $156.14 | $61.64 | 8.9% | $-8.36 (-11.94%) | $1.0700/acción (2026-11-16) | $0.00 | $0.00 |
| CVX | Energy | 0.311 | $224.78 | $204.10 | $63.56 | 9.2% | $-6.44 (-9.20%) | $1.7800/acción (2026-11-18) | $0.00 | $0.00 |
| JPM | Financials | 0.209 | $335.73 | $305.85 | $63.77 | 9.2% | $-6.23 (-8.90%) | $1.6500/acción (2026-10-06) | $0.00 | $0.00 |
| MSFT | Information Technology | 0.131 | $532.73 | $459.22 | $60.34 | 8.7% | $-9.66 (-13.80%) | $0.9800/acción (2026-11-19) | $0.00 | $0.00 |
| V | Financials | 0.172 | $406.96 | $431.98 | $74.30 | 10.8% | $4.30 (+6.15%) | $0.7800/acción (2026-11-10) | $0.00 | $0.00 |
| LMT | Industrials | 0.127 | $549.38 | $610.96 | $77.85 | 11.3% | $7.85 (+11.21%) | $3.6000/acción (2026-12-01) | $0.00 | $0.00 |
| TXN | Information Technology | 0.249 | $279.65 | $296.70 | $73.90 | 10.7% | $4.25 (+6.10%) | $1.5200/acción (2026-10-30) | $0.00 | $0.00 |

**Dividendos acumulados desde el inicio: $0.00**

## 🛰️ Satellite — técnico, corto/mediano plazo (30% del capital)

El motor multi-factor sobre el S&P 500 completo (SMA, momentum, RSI). ⚠️ Esta porción **no tiene edge validado fuera de muestra** — ver `GRADUATION_CRITERIA.md`. Es la parte de aprendizaje/experimentación, con riesgo acotado al 30% del capital.

| Ticker | Sector | Shares | Costo prom. | Precio actual | Valor total | % del sleeve | P&L no realizado |
|---|---|---|---|---|---|---|---|
| TMO | Health Care | 0.114 | $690.08 | $722.15 | $82.65 | 29.6% | $3.67 (+4.65%) |
| CRL | Health Care | 0.062 | $339.66 | $349.53 | $21.71 | 7.8% | $0.61 (+2.91%) |
| MAR | Consumer Discretionary | 0.027 | $396.80 | $401.46 | $10.69 | 3.8% | $0.12 (+1.17%) |
| J | Industrials | 0.327 | $154.68 | $145.79 | $47.64 | 17.0% | $-2.91 (-5.75%) |
| ALL | Financials | 0.038 | $268.70 | $257.98 | $9.73 | 3.5% | $-0.40 (-3.99%) |
| CVNA | Consumer Discretionary | 0.566 | $76.03 | $81.14 | $45.95 | 16.4% | $2.89 (+6.71%) |
| NCLH | Consumer Discretionary | 1.385 | $18.98 | $19.42 | $26.89 | 9.6% | $0.60 (+2.29%) |
| APP | Communication Services | 0.023 | $439.25 | $495.36 | $11.47 | 4.1% | $1.30 (+12.77%) |

### Concentración y correlación (informativo)

- Posiciones: 8 · N efectivo por peso (1/HHI): **5.17**
- Correlación promedio entre posiciones (retornos diarios, últimas 60 ruedas): **0.21** → N efectivo ajustado por correlación: **2.77**
- Por sector: Health Care 41% · Consumer Discretionary 33% · Industrials 19% · Communication Services 4% · Financials 4%

_Solo mide el riesgo; no cambia decisiones. Un tope sectorial y otras formas de diversificar ya se probaron y empeoraron el resultado fuera de muestra (ver `GRADUATION_CRITERIA.md`)._

### Movimientos ejecutados hoy

- **VENTA HAS** — 0.085 shares a $105.11 ($8.92). _Stop-loss: precio -12.2% desde el precio de entrada (umbral -12%)._

### Señales destacadas (top 15 + posiciones abiertas, de 503 tickers evaluados)

| Ticker | Sector | Score | Señal | Precio | Motivo principal |
|---|---|---|---|---|---|
| GNRC | Industrials | 70 | BUY | $229.14 | Tendencia de corto plazo alcista: SMA20 (217.19) por encima de SMA50 (203.83). |
| APP | Communication Services | 69 | BUY | $495.36 | Tendencia de corto plazo alcista: SMA20 (423.84) por encima de SMA50 (357.35). |
| MPWR | Information Technology | 68 | BUY | $1506.16 | Tendencia de corto plazo alcista: SMA20 (1352.24) por encima de SMA50 (1301.58). |
| CHTR | Communication Services | 67 | BUY | $176.86 | Tendencia de corto plazo alcista: SMA20 (162.03) por encima de SMA50 (135.78). |
| NCLH | Consumer Discretionary | 67 | BUY | $19.42 | Tendencia de corto plazo alcista: SMA20 (18.29) por encima de SMA50 (17.40). |
| CVNA | Consumer Discretionary | 66 | BUY | $81.14 | Tendencia de corto plazo alcista: SMA20 (74.11) por encima de SMA50 (69.28). |
| FTNT | Information Technology | 66 | BUY | $194.48 | Tendencia de corto plazo alcista: SMA20 (163.49) por encima de SMA50 (155.34). |
| AKAM | Information Technology | 64 | BUY | $118.92 | Tendencia de corto plazo alcista: SMA20 (104.20) por encima de SMA50 (95.55). |
| PANW | Information Technology | 61 | BUY | $493.46 | Tendencia de corto plazo alcista: SMA20 (429.85) por encima de SMA50 (383.47). |
| CMCSA | Communication Services | 60 | BUY | $26.43 | Tendencia de corto plazo alcista: SMA20 (25.79) por encima de SMA50 (24.34). |
| CSCO | Information Technology | 56 | HOLD | $132.07 | Tendencia de corto plazo alcista: SMA20 (111.48) por encima de SMA50 (106.66). |
| COHR | Information Technology | 56 | BUY | $283.93 | Tendencia de corto plazo alcista: SMA20 (247.38) por encima de SMA50 (233.09). |
| TKO | Communication Services | 54 | BUY | $219.83 | Tendencia de corto plazo alcista: SMA20 (206.35) por encima de SMA50 (191.98). |
| CPRT | Industrials | 52 | BUY | $33.19 | Tendencia de corto plazo alcista: SMA20 (31.38) por encima de SMA50 (30.55). |
| DRI | Consumer Discretionary | 52 | BUY | $244.33 | Tendencia de corto plazo alcista: SMA20 (238.11) por encima de SMA50 (228.01). |
| CRL | Health Care | 24 | HOLD | $349.53 | Tendencia de corto plazo alcista: SMA20 (341.00) por encima de SMA50 (336.63). |
| MAR | Consumer Discretionary | 20 | HOLD | $401.46 | Tendencia de corto plazo alcista: SMA20 (416.03) por encima de SMA50 (409.08). |
| ALL | Financials | 11 | HOLD | $257.98 | Tendencia de corto plazo alcista: SMA20 (260.90) por encima de SMA50 (257.65). |
| TMO | Health Care | 9 | HOLD | $722.15 | Tendencia de corto plazo alcista: SMA20 (692.90) por encima de SMA50 (691.46). |
| J | Industrials | -1 | HOLD | $145.79 | Tendencia de corto plazo bajista: SMA20 (148.98) por debajo de SMA50 (149.72). |
| STLD | Materials | -58 | SELL | $214.95 | Tendencia de corto plazo bajista: SMA20 (217.27) por debajo de SMA50 (229.16). |
| GL | Financials | -59 | SELL | $140.26 | Tendencia de corto plazo bajista: SMA20 (149.70) por debajo de SMA50 (156.66). |
| LEN | Consumer Discretionary | -59 | SELL | $62.05 | Tendencia de corto plazo bajista: SMA20 (76.63) por debajo de SMA50 (80.55). |
| NVR | Consumer Discretionary | -59 | SELL | $4826.86 | Tendencia de corto plazo bajista: SMA20 (5456.75) por debajo de SMA50 (5734.33). |
| UNH | Health Care | -59 | SELL | $346.92 | Tendencia de corto plazo bajista: SMA20 (348.64) por debajo de SMA50 (376.66). |
| LYB | Materials | -60 | SELL | $47.20 | Tendencia de corto plazo bajista: SMA20 (51.94) por debajo de SMA50 (58.13). |
| CRM | Information Technology | -60 | SELL | $155.27 | Tendencia de corto plazo bajista: SMA20 (176.80) por debajo de SMA50 (205.71). |
| PFG | Financials | -61 | SELL | $96.65 | Tendencia de corto plazo bajista: SMA20 (102.85) por debajo de SMA50 (107.15). |
| DOW | Materials | -62 | SELL | $25.91 | Tendencia de corto plazo bajista: SMA20 (27.72) por debajo de SMA50 (29.86). |
| CVS | Health Care | -63 | SELL | $79.11 | Tendencia de corto plazo bajista: SMA20 (81.34) por debajo de SMA50 (85.60). |
| PM | Consumer Staples | -64 | SELL | $180.72 | Tendencia de corto plazo bajista: SMA20 (183.60) por debajo de SMA50 (193.36). |
| IP | Materials | -67 | SELL | $28.75 | Tendencia de corto plazo bajista: SMA20 (30.92) por debajo de SMA50 (32.45). |
| EXPE | Consumer Discretionary | -68 | SELL | $235.34 | Tendencia de corto plazo bajista: SMA20 (245.17) por debajo de SMA50 (261.95). |
| EBAY | Consumer Discretionary | -69 | SELL | $98.77 | Tendencia de corto plazo bajista: SMA20 (106.82) por debajo de SMA50 (114.69). |
| IT | Information Technology | -73 | SELL | $169.64 | Tendencia de corto plazo bajista: SMA20 (180.20) por debajo de SMA50 (194.55). |

#### Detalle de razonamiento (señales destacadas)

**GNRC** (score 70, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (217.19) por encima de SMA50 (203.83).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 6.6%.
  - RSI 49: zona neutral.
**APP** (score 69, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (423.84) por encima de SMA50 (357.35).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 27.3%.
  - RSI 69: zona neutral.
**MPWR** (score 68, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (1352.24) por encima de SMA50 (1301.58).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 15.2%.
  - RSI 55: zona neutral.
**CHTR** (score 67, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (162.03) por encima de SMA50 (135.78).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 10.5%.
  - RSI 71: sobrecompra, riesgo de corrección.
**NCLH** (score 67, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (18.29) por encima de SMA50 (17.40).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 6.4%.
  - RSI 53: zona neutral.
**CVNA** (score 66, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (74.11) por encima de SMA50 (69.28).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 8.9%.
  - RSI 68: zona neutral.
**FTNT** (score 66, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (163.49) por encima de SMA50 (155.34).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 15.5%.
  - RSI 73: sobrecompra, riesgo de corrección.
**AKAM** (score 64, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (104.20) por encima de SMA50 (95.55).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 10.9%.
  - RSI 77: sobrecompra, riesgo de corrección.
**PANW** (score 61, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (429.85) por encima de SMA50 (383.47).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 8.4%.
  - RSI 74: sobrecompra, riesgo de corrección.
**CMCSA** (score 60, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (25.79) por encima de SMA50 (24.34).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 5.0%.
  - RSI 58: zona neutral.
**CSCO** (score 56, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (111.48) por encima de SMA50 (106.66).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 19.4%.
  - RSI 87: sobrecompra, riesgo de corrección.
  - Compra bloqueada por sobrecompra extrema (RSI 87 >= 80): se espera una corrección antes de entrar.
**COHR** (score 56, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (247.38) por encima de SMA50 (233.09).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: 18.8%.
  - RSI 57: zona neutral.
**TKO** (score 54, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (206.35) por encima de SMA50 (191.98).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 4.9%.
  - RSI 68: zona neutral.
**CPRT** (score 52, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (31.38) por encima de SMA50 (30.55).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 16.0%.
  - RSI 67: zona neutral.
**DRI** (score 52, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (238.11) por encima de SMA50 (228.01).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 2.5%.
  - RSI 51: zona neutral.
**CRL** (score 24, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (341.00) por encima de SMA50 (336.63).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 1.6%.
  - RSI 52: zona neutral.
**MAR** (score 20, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (416.03) por encima de SMA50 (409.08).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -5.7%.
  - RSI 28: sobreventa, posible rebote.
**ALL** (score 11, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (260.90) por encima de SMA50 (257.65).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -3.7%.
  - RSI 46: zona neutral.
**TMO** (score 9, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (692.90) por encima de SMA50 (691.46).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 1.9%.
  - RSI 64: zona neutral.
**J** (score -1, señal HOLD)
  - Tendencia de corto plazo bajista: SMA20 (148.98) por debajo de SMA50 (149.72).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -4.0%.
  - RSI 42: zona neutral.
**STLD** (score -58, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (217.27) por debajo de SMA50 (229.16).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -4.4%.
  - RSI 41: zona neutral.
**GL** (score -59, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (149.70) por debajo de SMA50 (156.66).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -9.6%.
  - RSI 25: sobreventa, posible rebote.
**LEN** (score -59, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (76.63) por debajo de SMA50 (80.55).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -21.0%.
  - RSI 15: sobreventa, posible rebote.
**NVR** (score -59, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (5456.75) por debajo de SMA50 (5734.33).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -13.3%.
  - RSI 17: sobreventa, posible rebote.
**UNH** (score -59, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (348.64) por debajo de SMA50 (376.66).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -3.3%.
  - RSI 49: zona neutral.
**LYB** (score -60, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (51.94) por debajo de SMA50 (58.13).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -11.6%.
  - RSI 17: sobreventa, posible rebote.
**CRM** (score -60, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (176.80) por debajo de SMA50 (205.71).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -13.6%.
  - RSI 12: sobreventa, posible rebote.
**PFG** (score -61, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (102.85) por debajo de SMA50 (107.15).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -9.8%.
  - RSI 32: zona neutral.
**DOW** (score -62, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (27.72) por debajo de SMA50 (29.86).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -10.0%.
  - RSI 20: sobreventa, posible rebote.
**CVS** (score -63, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (81.34) por debajo de SMA50 (85.60).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -5.6%.
  - RSI 45: zona neutral.
**PM** (score -64, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (183.60) por debajo de SMA50 (193.36).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -4.4%.
  - RSI 51: zona neutral.
**IP** (score -67, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (30.92) por debajo de SMA50 (32.45).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -10.3%.
  - RSI 32: zona neutral.
**EXPE** (score -68, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (245.17) por debajo de SMA50 (261.95).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -7.5%.
  - RSI 42: zona neutral.
**EBAY** (score -69, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (106.82) por debajo de SMA50 (114.69).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -9.8%.
  - RSI 32: zona neutral.
**IT** (score -73, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (180.20) por debajo de SMA50 (194.55).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -9.3%.
  - RSI 42: zona neutral.

---
_Generado automáticamente el 2026-12-21T20:01:51.791Z. Fuente de datos: Yahoo Finance (público, retrasado). No constituye asesoría financiera._
## Análisis cualitativo de cierre (agente con búsqueda web)

Las búsquedas web no devolvieron cobertura fechada del 2026-12-21 (cierre de S&P 500/Nasdaq ni noticias puntuales de los tickers del core o del satellite): los resultados eran de otras fechas. Por eso no se atribuye el movimiento del día a ninguna noticia concreta; sin fuente verificable no se inventa explicación.

### Core (largo plazo)

Sin noticias relevantes verificables de hoy para JNJ, PG, KO, XOM, CVX, JPM, MSFT, V, LMT ni TXN. El gatillo de venta de JNJ (payout ratio por encima de 100%) viene de research-notes y no pudo contrastarse con noticias de hoy.

### Satellite (técnico)

Sin noticias relevantes verificables de hoy para las posiciones o señales destacadas. La venta de HAS fue por stop-loss técnico (-12.2%), no por una noticia confirmada.

### Fuentes

- [Stock Market Today, June 2 (Nasdaq) — referencia, no es de hoy](https://nasdaq.com/articles/stock-market-today-june-2-chipmakers-drive-sp-500-another-record-close)

⚠️ Este análisis cualitativo es generado por un agente con búsqueda web, no está validado por backtest, y sigue siendo parte de una simulación 100% educativa — no es asesoría financiera real.
