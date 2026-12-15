# Reporte diario de inversión (simulado) — 2026-12-15

> ⚠️ **Simulación educativa con dinero ficticio.** No es asesoría financiera real ni una recomendación de inversión. No constituye asesoría financiera.

## Resumen combinado (core + satellite)

- Capital inicial total: $1000.00
- Valor total hoy: **$929.27**
- P&L acumulado: $-70.73 (-7.07%)
- Core (70%, largo plazo): $664.18 (-5.12%) | Satellite (30%, técnico): $265.09 (-11.64%)

**Régimen de mercado: BAJISTA** (benchmark vs su SMA200) — _solo informativo, no bloquea trades del satellite: lo probamos como filtro y empeoró el resultado fuera de muestra (ver validación multi-régimen)._

## Panorama de riesgo macro (contexto, no predicción)

- **VIX**: 24.44 — ELEVADO (Por encima del promedio histórico (~15-20).) Variación 10d: +6.1 pts.
- **Curva de rendimientos (10 años vs 3 meses)**: +0.57 pts — normal (sin inversión).
- **Spread de crédito (proxy HYG vs LQD, 20d)**: -2.05 pts — **ESTRÉS**.
- **Índice dólar (DXY)**: 105.73 (variación 10d: +0.89)

## 🏛️ Core — largo plazo, dividendos (70% del capital)

Comprado una sola vez, en partes iguales, en empresas de calidad con dividendo real. No se tradea con señales técnicas diarias — la lógica acá es "ser dueño y aguantar", no "adivinar el próximo movimiento".

| Ticker | Sector | Shares | Costo prom. | Precio actual | Valor total | % del sleeve | P&L no realizado | Último dividendo (de la empresa) | Cobrado este año | Cobrado desde el inicio |
|---|---|---|---|---|---|---|---|---|---|---|
| JNJ | Health Care | 0.270 | $259.61 | $256.74 | $69.22 | 10.4% | $-0.78 (-1.11%) | $1.3400/acción (2026-11-24) | $0.00 | $0.00 |
| PG | Consumer Staples | 0.442 | $158.20 | $171.77 | $76.00 | 11.4% | $6.00 (+8.58%) | $1.0890/acción (2026-10-23) | $0.00 | $0.00 |
| KO | Consumer Staples | 0.755 | $92.72 | $93.58 | $70.65 | 10.6% | $0.65 (+0.93%) | $0.5300/acción (2026-12-01) | $0.00 | $0.00 |
| XOM | Energy | 0.395 | $177.30 | $147.37 | $58.18 | 8.8% | $-11.82 (-16.88%) | $1.0700/acción (2026-11-16) | $0.00 | $0.00 |
| CVX | Energy | 0.311 | $224.78 | $192.15 | $59.84 | 9.0% | $-10.16 (-14.52%) | $1.7800/acción (2026-11-18) | $0.00 | $0.00 |
| JPM | Financials | 0.209 | $335.73 | $292.56 | $61.00 | 9.2% | $-9.00 (-12.86%) | $1.6500/acción (2026-10-06) | $0.00 | $0.00 |
| MSFT | Information Technology | 0.131 | $532.73 | $425.99 | $55.97 | 8.4% | $-14.03 (-20.04%) | $0.9800/acción (2026-11-19) | $0.00 | $0.00 |
| V | Financials | 0.172 | $406.96 | $418.40 | $71.97 | 10.8% | $1.97 (+2.81%) | $0.7800/acción (2026-11-10) | $0.00 | $0.00 |
| LMT | Industrials | 0.127 | $549.38 | $592.61 | $75.51 | 11.4% | $5.51 (+7.87%) | $3.6000/acción (2026-12-01) | $0.00 | $0.00 |
| TXN | Information Technology | 0.249 | $279.65 | $264.32 | $65.83 | 9.9% | $-3.82 (-5.48%) | $1.5200/acción (2026-10-30) | $0.00 | $0.00 |

**Dividendos acumulados desde el inicio: $0.00**

## 🛰️ Satellite — técnico, corto/mediano plazo (30% del capital)

El motor multi-factor sobre el S&P 500 completo (SMA, momentum, RSI). ⚠️ Esta porción **no tiene edge validado fuera de muestra** — ver `GRADUATION_CRITERIA.md`. Es la parte de aprendizaje/experimentación, con riesgo acotado al 30% del capital.

| Ticker | Sector | Shares | Costo prom. | Precio actual | Valor total | % del sleeve | P&L no realizado |
|---|---|---|---|---|---|---|---|
| TMO | Health Care | 0.114 | $690.08 | $663.90 | $75.99 | 28.7% | $-3.00 (-3.79%) |
| CRL | Health Care | 0.062 | $339.66 | $323.69 | $20.11 | 7.6% | $-0.99 (-4.70%) |
| MAR | Consumer Discretionary | 0.027 | $396.80 | $401.84 | $10.70 | 4.0% | $0.13 (+1.27%) |
| J | Industrials | 0.327 | $154.68 | $143.54 | $46.91 | 17.7% | $-3.64 (-7.20%) |
| ALL | Financials | 0.038 | $268.70 | $248.39 | $9.37 | 3.5% | $-0.77 (-7.56%) |
| CVNA | Consumer Discretionary | 0.566 | $76.03 | $76.72 | $43.45 | 16.4% | $0.39 (+0.91%) |
| NCLH | Consumer Discretionary | 1.385 | $18.98 | $17.91 | $24.80 | 9.4% | $-1.49 (-5.66%) |
| APP | Communication Services | 0.023 | $439.25 | $434.99 | $10.07 | 3.8% | $-0.10 (-0.97%) |
| HAS | Consumer Discretionary | 0.085 | $119.69 | $117.03 | $9.94 | 3.7% | $-0.23 (-2.23%) |

### Concentración y correlación (informativo)

- Posiciones: 9 · N efectivo por peso (1/HHI): **5.60**
- Correlación promedio entre posiciones (retornos diarios, últimas 60 ruedas): **0.21** → N efectivo ajustado por correlación: **2.84**
- Por sector: Health Care 38% · Consumer Discretionary 35% · Industrials 19% · Communication Services 4% · Financials 4%

_Solo mide el riesgo; no cambia decisiones. Un tope sectorial y otras formas de diversificar ya se probaron y empeoraron el resultado fuera de muestra (ver `GRADUATION_CRITERIA.md`)._

### Movimientos ejecutados hoy

_No se ejecutaron movimientos hoy._

### Señales destacadas (top 15 + posiciones abiertas, de 503 tickers evaluados)

| Ticker | Sector | Score | Señal | Precio | Motivo principal |
|---|---|---|---|---|---|
| BIIB | Health Care | 72 | BUY | $295.13 | Tendencia de corto plazo alcista: SMA20 (276.61) por encima de SMA50 (256.33). |
| PANW | Information Technology | 67 | BUY | $444.92 | Tendencia de corto plazo alcista: SMA20 (402.72) por encima de SMA50 (378.39). |
| CHTR | Communication Services | 65 | BUY | $173.36 | Tendencia de corto plazo alcista: SMA20 (153.69) por encima de SMA50 (130.23). |
| CPRT | Industrials | 61 | BUY | $32.88 | Tendencia de corto plazo alcista: SMA20 (31.08) por encima de SMA50 (30.10). |
| DLTR | Consumer Staples | 61 | BUY | $144.02 | Tendencia de corto plazo alcista: SMA20 (146.10) por encima de SMA50 (135.91). |
| MCD | Consumer Discretionary | 59 | BUY | $284.25 | Tendencia de corto plazo alcista: SMA20 (279.22) por encima de SMA50 (263.74). |
| TKO | Communication Services | 59 | HOLD | $222.23 | Tendencia de corto plazo alcista: SMA20 (200.62) por encima de SMA50 (189.64). |
| TSN | Consumer Staples | 58 | BUY | $64.06 | Tendencia de corto plazo alcista: SMA20 (63.10) por encima de SMA50 (58.87). |
| REGN | Health Care | 57 | BUY | $1012.78 | Tendencia de corto plazo alcista: SMA20 (994.28) por encima de SMA50 (904.76). |
| DPZ | Consumer Discretionary | 56 | BUY | $361.89 | Tendencia de corto plazo alcista: SMA20 (358.10) por encima de SMA50 (334.03). |
| EW | Health Care | 56 | BUY | $105.22 | Tendencia de corto plazo alcista: SMA20 (105.47) por encima de SMA50 (98.24). |
| ZBH | Health Care | 56 | BUY | $105.58 | Tendencia de corto plazo alcista: SMA20 (106.26) por encima de SMA50 (101.22). |
| YUM | Consumer Discretionary | 55 | BUY | $169.65 | Tendencia de corto plazo alcista: SMA20 (165.64) por encima de SMA50 (157.80). |
| CMCSA | Communication Services | 54 | BUY | $25.89 | Tendencia de corto plazo alcista: SMA20 (25.61) por encima de SMA50 (23.94). |
| LH | Health Care | 53 | BUY | $374.83 | Tendencia de corto plazo alcista: SMA20 (375.10) por encima de SMA50 (354.69). |
| CVNA | Consumer Discretionary | 52 | BUY | $76.72 | Tendencia de corto plazo alcista: SMA20 (72.12) por encima de SMA50 (68.06). |
| APP | Communication Services | 46 | BUY | $434.99 | Tendencia de corto plazo alcista: SMA20 (405.55) por encima de SMA50 (342.03). |
| HAS | Consumer Discretionary | 40 | BUY | $117.03 | Tendencia de corto plazo alcista: SMA20 (114.57) por encima de SMA50 (111.98). |
| ALL | Financials | 35 | BUY | $248.39 | Tendencia de corto plazo alcista: SMA20 (263.76) por encima de SMA50 (255.56). |
| MAR | Consumer Discretionary | 26 | HOLD | $401.84 | Tendencia de corto plazo alcista: SMA20 (419.70) por encima de SMA50 (406.04). |
| J | Industrials | 14 | HOLD | $143.54 | Tendencia de corto plazo alcista: SMA20 (151.07) por encima de SMA50 (149.22). |
| TMO | Health Care | 12 | HOLD | $663.90 | Tendencia de corto plazo alcista: SMA20 (687.96) por encima de SMA50 (687.59). |
| NCLH | Consumer Discretionary | 8 | HOLD | $17.91 | Tendencia de corto plazo alcista: SMA20 (17.98) por encima de SMA50 (17.13). |
| CRL | Health Care | 7 | HOLD | $323.69 | Tendencia de corto plazo alcista: SMA20 (337.75) por encima de SMA50 (333.27). |
| GLW | Information Technology | -78 | SELL | $99.04 | Tendencia de corto plazo bajista: SMA20 (106.61) por debajo de SMA50 (120.47). |
| INTC | Information Technology | -78 | SELL | $52.22 | Tendencia de corto plazo bajista: SMA20 (56.38) por debajo de SMA50 (71.66). |
| HOOD | Financials | -79 | SELL | $64.61 | Tendencia de corto plazo bajista: SMA20 (68.87) por debajo de SMA50 (83.58). |
| VRT | Industrials | -79 | SELL | $170.22 | Tendencia de corto plazo bajista: SMA20 (183.02) por debajo de SMA50 (202.64). |
| GEV | Industrials | -80 | SELL | $715.38 | Tendencia de corto plazo bajista: SMA20 (748.42) por debajo de SMA50 (829.99). |
| ON | Information Technology | -80 | SELL | $61.92 | Tendencia de corto plazo bajista: SMA20 (65.31) por debajo de SMA50 (70.30). |
| DELL | Information Technology | -81 | SELL | $300.18 | Tendencia de corto plazo bajista: SMA20 (325.01) por debajo de SMA50 (399.46). |
| KLAC | Information Technology | -81 | SELL | $135.09 | Tendencia de corto plazo bajista: SMA20 (141.51) por debajo de SMA50 (154.42). |
| MCHP | Information Technology | -81 | SELL | $57.72 | Tendencia de corto plazo bajista: SMA20 (59.77) por debajo de SMA50 (66.89). |
| CIEN | Information Technology | -82 | SELL | $249.95 | Tendencia de corto plazo bajista: SMA20 (262.09) por debajo de SMA50 (305.46). |
| SNDK | Information Technology | -82 | SELL | $83.17 | Tendencia de corto plazo bajista: SMA20 (89.33) por debajo de SMA50 (128.00). |
| TER | Information Technology | -82 | SELL | $223.16 | Tendencia de corto plazo bajista: SMA20 (227.60) por debajo de SMA50 (276.96). |
| ADI | Information Technology | -83 | SELL | $330.15 | Tendencia de corto plazo bajista: SMA20 (348.97) por debajo de SMA50 (380.90). |
| STX | Information Technology | -84 | SELL | $520.83 | Tendencia de corto plazo bajista: SMA20 (523.23) por debajo de SMA50 (593.13). |
| BE | Industrials | -85 | SELL | $180.43 | Tendencia de corto plazo bajista: SMA20 (183.72) por debajo de SMA50 (206.47). |

#### Detalle de razonamiento (señales destacadas)

**BIIB** (score 72, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (276.61) por encima de SMA50 (256.33).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 15.5%.
  - RSI 63: zona neutral.
**PANW** (score 67, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (402.72) por encima de SMA50 (378.39).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 11.9%.
  - RSI 72: sobrecompra, riesgo de corrección.
**CHTR** (score 65, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (153.69) por encima de SMA50 (130.23).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 18.0%.
  - RSI 75: sobrecompra, riesgo de corrección.
**CPRT** (score 61, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (31.08) por encima de SMA50 (30.10).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 8.7%.
  - RSI 52: zona neutral.
**DLTR** (score 61, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (146.10) por encima de SMA50 (135.91).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 1.0%.
  - RSI 36: zona neutral.
**MCD** (score 59, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (279.22) por encima de SMA50 (263.74).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 4.6%.
  - RSI 58: zona neutral.
**TKO** (score 59, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (200.62) por encima de SMA50 (189.64).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 9.6%.
  - RSI 88: sobrecompra, riesgo de corrección.
  - Compra bloqueada por sobrecompra extrema (RSI 88 >= 80): se espera una corrección antes de entrar.
**TSN** (score 58, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (63.10) por encima de SMA50 (58.87).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 3.9%.
  - RSI 57: zona neutral.
**REGN** (score 57, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (994.28) por encima de SMA50 (904.76).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 3.6%.
  - RSI 57: zona neutral.
**DPZ** (score 56, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (358.10) por encima de SMA50 (334.03).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 2.9%.
  - RSI 55: zona neutral.
**EW** (score 56, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (105.47) por encima de SMA50 (98.24).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 1.1%.
  - RSI 46: zona neutral.
**ZBH** (score 56, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (106.26) por encima de SMA50 (101.22).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 0.2%.
  - RSI 41: zona neutral.
**YUM** (score 55, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (165.64) por encima de SMA50 (157.80).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 3.9%.
  - RSI 61: zona neutral.
**CMCSA** (score 54, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (25.61) por encima de SMA50 (23.94).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 2.1%.
  - RSI 54: zona neutral.
**LH** (score 53, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (375.10) por encima de SMA50 (354.69).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 0.8%.
  - RSI 49: zona neutral.
**CVNA** (score 52, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (72.12) por encima de SMA50 (68.06).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 5.2%.
  - RSI 72: sobrecompra, riesgo de corrección.
**APP** (score 46, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (405.55) por encima de SMA50 (342.03).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 1.7%.
  - RSI 66: zona neutral.
**HAS** (score 40, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (114.57) por encima de SMA50 (111.98).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 5.7%.
  - RSI 59: zona neutral.
**ALL** (score 35, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (263.76) por encima de SMA50 (255.56).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -5.1%.
  - RSI 26: sobreventa, posible rebote.
**MAR** (score 26, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (419.70) por encima de SMA50 (406.04).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -6.0%.
  - RSI 37: zona neutral.
**J** (score 14, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (151.07) por encima de SMA50 (149.22).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -4.2%.
  - RSI 39: zona neutral.
**TMO** (score 12, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (687.96) por encima de SMA50 (687.59).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -1.9%.
  - RSI 38: zona neutral.
**NCLH** (score 8, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (17.98) por encima de SMA50 (17.13).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -6.0%.
  - RSI 57: zona neutral.
**CRL** (score 7, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (337.75) por encima de SMA50 (333.27).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -6.1%.
  - RSI 43: zona neutral.
**GLW** (score -78, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (106.61) por debajo de SMA50 (120.47).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -16.2%.
  - RSI 47: zona neutral.
**INTC** (score -78, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (56.38) por debajo de SMA50 (71.66).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -16.5%.
  - RSI 46: zona neutral.
**HOOD** (score -79, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (68.87) por debajo de SMA50 (83.58).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -12.5%.
  - RSI 48: zona neutral.
**VRT** (score -79, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (183.02) por debajo de SMA50 (202.64).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -16.0%.
  - RSI 48: zona neutral.
**GEV** (score -80, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (748.42) por debajo de SMA50 (829.99).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -10.9%.
  - RSI 49: zona neutral.
**ON** (score -80, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (65.31) por debajo de SMA50 (70.30).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -14.5%.
  - RSI 51: zona neutral.
**DELL** (score -81, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (325.01) por debajo de SMA50 (399.46).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -15.0%.
  - RSI 51: zona neutral.
**KLAC** (score -81, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (141.51) por debajo de SMA50 (154.42).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -11.5%.
  - RSI 51: zona neutral.
**MCHP** (score -81, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (59.77) por debajo de SMA50 (66.89).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -10.4%.
  - RSI 52: zona neutral.
**CIEN** (score -82, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (262.09) por debajo de SMA50 (305.46).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -15.6%.
  - RSI 54: zona neutral.
**SNDK** (score -82, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (89.33) por debajo de SMA50 (128.00).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -11.4%.
  - RSI 54: zona neutral.
**TER** (score -82, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (227.60) por debajo de SMA50 (276.96).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -10.3%.
  - RSI 54: zona neutral.
**ADI** (score -83, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (348.97) por debajo de SMA50 (380.90).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -10.3%.
  - RSI 56: zona neutral.
**STX** (score -84, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (523.23) por debajo de SMA50 (593.13).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -12.3%.
  - RSI 56: zona neutral.
**BE** (score -85, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (183.72) por debajo de SMA50 (206.47).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -20.6%.
  - RSI 58: zona neutral.

---
_Generado automáticamente el 2026-12-15T20:06:55.971Z. Fuente de datos: Yahoo Finance (público, retrasado). No constituye asesoría financiera._
## Análisis cualitativo de cierre (agente con búsqueda web)

Resumen: las búsquedas no devolvieron un cierre confirmado del 15-dic; lo último verificable es el lunes 14-dic (S&P 500 6.984,58, -1,15%; Nasdaq 23.308,75, -1,18%), con debilidad en tecnología y chips antes de los resultados de Oracle y temor a una suba de tasas de la Fed. Hoy el portfolio combinado cerró en $929,27 (-1,6% vs. ayer), con el régimen de mercado en BAJISTA.

### Core (largo plazo)

- **JNJ**: la guía 2027 quedó por debajo de lo esperado y el precio retrocedió ~3% en la semana; Morgan Stanley subió su objetivo a $310 (overweight). Refuerza la cautela del gatillo de venta ya detectado (payout ratio), aunque el consenso de analistas sigue positivo.
- **MSFT**: cayó ~2,7% el 14-dic por caídas de Azure; hoy rebota levemente tras sumarla JPMorgan a su Analyst Focus List (objetivo $625). Consistente con el caso alcista (4/4 beats, consenso strong_buy); el golpe parece operativo, no estructural.
- **XOM / CVX**: el petróleo está en mínimos de 4 meses por temor a exceso de oferta en 2027, y ambas tuvieron su peor día desde abril de 2025 el 11-dic (~-5%). Contradice en parte el caso alcista de corto plazo y reaviva dudas sobre la sostenibilidad del dividendo; los P&L no realizados (-17% y -15%) lo reflejan.

### Satellite (técnico)

Sin noticias relevantes verificadas para las posiciones abiertas del satellite; no hubo trades hoy.

### Fuentes

- [Stock Market Close December 14, 2026](https://portfolio-terminal.com/markets/stock-market-close/december-14-2026)
- [Dow drops nearly 500 points as tech and bank stocks flounder (CNBC)](https://www.cnbc.com/2026/12/13/stock-market-today-live-updates.html)
- [Morgan Stanley sube objetivo de JNJ (MarketBeat)](https://www.marketbeat.com/instant-alerts/analyst-johnson-johnson-nyse-jnj-stock-price-target-raised-at-morgan-stanley-2026-12-15/)
- [J&J Stock Falls 3% in a Week (TradingView)](https://www.tradingview.com/news/zacks:7d7f1fa9f094b:0-j-j-stock-falls-3-in-a-week-buy-the-dip-or-stay-cautious/)
- [Microsoft Stock Rises: What's Happening? (Benzinga)](https://www.benzinga.com/trading-ideas/movers/26/12/64165282/microsoft-stock-rises-whats-happening)
- [Microsoft Stock Falls 2.7% After Azure Outages](https://www.heygotrade.com/en/news/microsoft-msft-stock-news-december-15-2026/)
- [Exxon and Chevron Stock Just Had Their Worst Day Since the Tariff Crash (24/7 Wall St.)](https://247wallst.com/investing/2026/12/12/exxon-and-chevron-stock-just-had-their-worst-day-since-the-tariff-crash/)

⚠️ Este análisis cualitativo es generado por un agente con búsqueda web, no está validado por backtest, y sigue siendo parte de una simulación 100% educativa — no es asesoría financiera real.
