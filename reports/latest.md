# Reporte diario de inversión (simulado) — 2026-12-16

> ⚠️ **Simulación educativa con dinero ficticio.** No es asesoría financiera real ni una recomendación de inversión. No constituye asesoría financiera.

## Resumen combinado (core + satellite)

- Capital inicial total: $1000.00
- Valor total hoy: **$933.59**
- P&L acumulado: $-66.41 (-6.64%)
- Core (70%, largo plazo): $663.44 (-5.22%) | Satellite (30%, técnico): $270.15 (-9.95%)

**Régimen de mercado: BAJISTA** (benchmark vs su SMA200) — _solo informativo, no bloquea trades del satellite: lo probamos como filtro y empeoró el resultado fuera de muestra (ver validación multi-régimen)._

## Panorama de riesgo macro (contexto, no predicción)

- **VIX**: 23.59 — ELEVADO (Por encima del promedio histórico (~15-20).) Variación 10d: +5.1 pts.
- **Curva de rendimientos (10 años vs 3 meses)**: +0.62 pts — normal (sin inversión).
- **Spread de crédito (proxy HYG vs LQD, 20d)**: -1.60 pts — **ESTRÉS**.
- **Índice dólar (DXY)**: 106.62 (variación 10d: +1.58)

## 🏛️ Core — largo plazo, dividendos (70% del capital)

Comprado una sola vez, en partes iguales, en empresas de calidad con dividendo real. No se tradea con señales técnicas diarias — la lógica acá es "ser dueño y aguantar", no "adivinar el próximo movimiento".

| Ticker | Sector | Shares | Costo prom. | Precio actual | Valor total | % del sleeve | P&L no realizado | Último dividendo (de la empresa) | Cobrado este año | Cobrado desde el inicio |
|---|---|---|---|---|---|---|---|---|---|---|
| JNJ | Health Care | 0.270 | $259.61 | $254.98 | $68.75 | 10.4% | $-1.25 (-1.79%) | $1.3400/acción (2026-11-24) | $0.00 | $0.00 |
| PG | Consumer Staples | 0.442 | $158.20 | $173.31 | $76.69 | 11.6% | $6.69 (+9.55%) | $1.0890/acción (2026-10-23) | $0.00 | $0.00 |
| KO | Consumer Staples | 0.755 | $92.72 | $92.99 | $70.20 | 10.6% | $0.20 (+0.29%) | $0.5300/acción (2026-12-01) | $0.00 | $0.00 |
| XOM | Energy | 0.395 | $177.30 | $146.84 | $57.97 | 8.7% | $-12.03 (-17.18%) | $1.0700/acción (2026-11-16) | $0.00 | $0.00 |
| CVX | Energy | 0.311 | $224.78 | $192.30 | $59.89 | 9.0% | $-10.11 (-14.45%) | $1.7800/acción (2026-11-18) | $0.00 | $0.00 |
| JPM | Financials | 0.209 | $335.73 | $291.45 | $60.77 | 9.2% | $-9.23 (-13.19%) | $1.6500/acción (2026-10-06) | $0.00 | $0.00 |
| MSFT | Information Technology | 0.131 | $532.73 | $425.00 | $55.84 | 8.4% | $-14.16 (-20.22%) | $0.9800/acción (2026-11-19) | $0.00 | $0.00 |
| V | Financials | 0.172 | $406.96 | $419.81 | $72.21 | 10.9% | $2.21 (+3.16%) | $0.7800/acción (2026-11-10) | $0.00 | $0.00 |
| LMT | Industrials | 0.127 | $549.38 | $574.92 | $73.25 | 11.0% | $3.25 (+4.65%) | $3.6000/acción (2026-12-01) | $0.00 | $0.00 |
| TXN | Information Technology | 0.249 | $279.65 | $272.49 | $67.87 | 10.2% | $-1.78 (-2.56%) | $1.5200/acción (2026-10-30) | $0.00 | $0.00 |

**Dividendos acumulados desde el inicio: $0.00**

## 🛰️ Satellite — técnico, corto/mediano plazo (30% del capital)

El motor multi-factor sobre el S&P 500 completo (SMA, momentum, RSI). ⚠️ Esta porción **no tiene edge validado fuera de muestra** — ver `GRADUATION_CRITERIA.md`. Es la parte de aprendizaje/experimentación, con riesgo acotado al 30% del capital.

| Ticker | Sector | Shares | Costo prom. | Precio actual | Valor total | % del sleeve | P&L no realizado |
|---|---|---|---|---|---|---|---|
| TMO | Health Care | 0.114 | $690.08 | $695.97 | $79.66 | 29.5% | $0.67 (+0.85%) |
| CRL | Health Care | 0.062 | $339.66 | $341.25 | $21.20 | 7.8% | $0.10 (+0.47%) |
| MAR | Consumer Discretionary | 0.027 | $396.80 | $396.46 | $10.56 | 3.9% | $-0.01 (-0.09%) |
| J | Industrials | 0.327 | $154.68 | $143.82 | $47.00 | 17.4% | $-3.55 (-7.02%) |
| ALL | Financials | 0.038 | $268.70 | $245.37 | $9.26 | 3.4% | $-0.88 (-8.68%) |
| CVNA | Consumer Discretionary | 0.566 | $76.03 | $77.00 | $43.60 | 16.1% | $0.55 (+1.27%) |
| NCLH | Consumer Discretionary | 1.385 | $18.98 | $17.92 | $24.82 | 9.2% | $-1.47 (-5.59%) |
| APP | Communication Services | 0.023 | $439.25 | $443.36 | $10.27 | 3.8% | $0.10 (+0.94%) |
| HAS | Consumer Discretionary | 0.085 | $119.69 | $118.13 | $10.03 | 3.7% | $-0.13 (-1.31%) |

### Concentración y correlación (informativo)

- Posiciones: 9 · N efectivo por peso (1/HHI): **5.51**
- Correlación promedio entre posiciones (retornos diarios, últimas 60 ruedas): **0.22** → N efectivo ajustado por correlación: **2.79**
- Por sector: Health Care 39% · Consumer Discretionary 35% · Industrials 18% · Communication Services 4% · Financials 4%

_Solo mide el riesgo; no cambia decisiones. Un tope sectorial y otras formas de diversificar ya se probaron y empeoraron el resultado fuera de muestra (ver `GRADUATION_CRITERIA.md`)._

### Movimientos ejecutados hoy

_No se ejecutaron movimientos hoy._

### Señales destacadas (top 15 + posiciones abiertas, de 503 tickers evaluados)

| Ticker | Sector | Score | Señal | Precio | Motivo principal |
|---|---|---|---|---|---|
| BIIB | Health Care | 68 | BUY | $299.99 | Tendencia de corto plazo alcista: SMA20 (279.03) por encima de SMA50 (257.86). |
| CHTR | Communication Services | 68 | BUY | $172.52 | Tendencia de corto plazo alcista: SMA20 (155.40) por encima de SMA50 (131.51). |
| CPRT | Industrials | 66 | BUY | $32.67 | Tendencia de corto plazo alcista: SMA20 (31.14) por encima de SMA50 (30.22). |
| PANW | Information Technology | 66 | BUY | $455.65 | Tendencia de corto plazo alcista: SMA20 (409.77) por encima de SMA50 (379.00). |
| TKO | Communication Services | 60 | HOLD | $223.51 | Tendencia de corto plazo alcista: SMA20 (201.68) por encima de SMA50 (189.89). |
| DPZ | Consumer Discretionary | 59 | BUY | $361.89 | Tendencia de corto plazo alcista: SMA20 (356.86) por encima de SMA50 (333.43). |
| CVNA | Consumer Discretionary | 56 | BUY | $77.00 | Tendencia de corto plazo alcista: SMA20 (72.39) por encima de SMA50 (68.31). |
| APP | Communication Services | 54 | BUY | $443.36 | Tendencia de corto plazo alcista: SMA20 (407.65) por encima de SMA50 (345.28). |
| EW | Health Care | 54 | BUY | $106.18 | Tendencia de corto plazo alcista: SMA20 (105.48) por encima de SMA50 (98.62). |
| ZBH | Health Care | 54 | BUY | $104.39 | Tendencia de corto plazo alcista: SMA20 (106.33) por encima de SMA50 (101.50). |
| CMCSA | Communication Services | 53 | BUY | $25.50 | Tendencia de corto plazo alcista: SMA20 (25.61) por encima de SMA50 (24.02). |
| MCD | Consumer Discretionary | 53 | BUY | $280.57 | Tendencia de corto plazo alcista: SMA20 (279.48) por encima de SMA50 (264.70). |
| DLTR | Consumer Staples | 52 | BUY | $147.01 | Tendencia de corto plazo alcista: SMA20 (146.38) por encima de SMA50 (136.49). |
| REGN | Health Care | 52 | BUY | $1026.61 | Tendencia de corto plazo alcista: SMA20 (997.66) por encima de SMA50 (910.49). |
| CLX | Consumer Staples | 51 | BUY | $110.00 | Tendencia de corto plazo alcista: SMA20 (110.28) por encima de SMA50 (99.41). |
| HAS | Consumer Discretionary | 30 | HOLD | $118.13 | Tendencia de corto plazo alcista: SMA20 (114.55) por encima de SMA50 (112.52). |
| ALL | Financials | 24 | HOLD | $245.37 | Tendencia de corto plazo alcista: SMA20 (262.48) por encima de SMA50 (255.96). |
| MAR | Consumer Discretionary | 21 | HOLD | $396.46 | Tendencia de corto plazo alcista: SMA20 (418.23) por encima de SMA50 (406.68). |
| TMO | Health Care | 5 | HOLD | $695.97 | Tendencia de corto plazo alcista: SMA20 (687.93) por encima de SMA50 (687.89). |
| NCLH | Consumer Discretionary | 4 | HOLD | $17.92 | Tendencia de corto plazo alcista: SMA20 (17.99) por encima de SMA50 (17.17). |
| J | Industrials | 1 | HOLD | $143.82 | Tendencia de corto plazo alcista: SMA20 (150.32) por encima de SMA50 (149.30). |
| CRL | Health Care | 0 | HOLD | $341.25 | Tendencia de corto plazo alcista: SMA20 (338.08) por encima de SMA50 (333.95). |
| ON | Information Technology | -73 | SELL | $64.89 | Tendencia de corto plazo bajista: SMA20 (65.09) por debajo de SMA50 (69.85). |
| BKR | Energy | -74 | SELL | $44.47 | Tendencia de corto plazo bajista: SMA20 (46.99) por debajo de SMA50 (50.51). |
| EXPE | Consumer Discretionary | -74 | SELL | $231.05 | Tendencia de corto plazo bajista: SMA20 (246.03) por debajo de SMA50 (263.93). |
| GEV | Industrials | -74 | SELL | $763.72 | Tendencia de corto plazo bajista: SMA20 (747.15) por debajo de SMA50 (824.51). |
| GOOG | Communication Services | -74 | SELL | $262.20 | Tendencia de corto plazo bajista: SMA20 (275.87) por debajo de SMA50 (297.01). |
| FCX | Materials | -76 | SELL | $48.32 | Tendencia de corto plazo bajista: SMA20 (50.70) por debajo de SMA50 (59.36). |
| FIX | Industrials | -77 | SELL | $1145.69 | Tendencia de corto plazo bajista: SMA20 (1139.40) por debajo de SMA50 (1242.51). |
| GLW | Information Technology | -78 | SELL | $106.03 | Tendencia de corto plazo bajista: SMA20 (106.49) por debajo de SMA50 (119.22). |
| ETN | Industrials | -79 | SELL | $313.77 | Tendencia de corto plazo bajista: SMA20 (329.20) por debajo de SMA50 (359.07). |
| INTC | Information Technology | -79 | SELL | $53.81 | Tendencia de corto plazo bajista: SMA20 (56.26) por debajo de SMA50 (70.46). |
| HOOD | Financials | -79 | SELL | $64.59 | Tendencia de corto plazo bajista: SMA20 (68.61) por debajo de SMA50 (82.62). |
| SMCI | Information Technology | -79 | SELL | $23.01 | Tendencia de corto plazo bajista: SMA20 (23.40) por debajo de SMA50 (29.08). |
| DELL | Information Technology | -82 | SELL | $322.84 | Tendencia de corto plazo bajista: SMA20 (324.92) por debajo de SMA50 (394.42). |
| VRT | Industrials | -82 | SELL | $181.00 | Tendencia de corto plazo bajista: SMA20 (182.46) por debajo de SMA50 (201.16). |
| BE | Industrials | -88 | SELL | $191.94 | Tendencia de corto plazo bajista: SMA20 (184.53) por debajo de SMA50 (204.35). |

#### Detalle de razonamiento (señales destacadas)

**BIIB** (score 68, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (279.03) por encima de SMA50 (257.86).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 15.5%.
  - RSI 70: zona neutral.
**CHTR** (score 68, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (155.40) por encima de SMA50 (131.51).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 13.3%.
  - RSI 69: zona neutral.
**CPRT** (score 66, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (31.14) por encima de SMA50 (30.22).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 10.2%.
  - RSI 48: zona neutral.
**PANW** (score 66, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (409.77) por encima de SMA50 (379.00).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 12.6%.
  - RSI 73: sobrecompra, riesgo de corrección.
**TKO** (score 60, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (201.68) por encima de SMA50 (189.89).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 10.1%.
  - RSI 88: sobrecompra, riesgo de corrección.
  - Compra bloqueada por sobrecompra extrema (RSI 88 >= 80): se espera una corrección antes de entrar.
**DPZ** (score 59, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (356.86) por encima de SMA50 (333.43).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 3.6%.
  - RSI 52: zona neutral.
**CVNA** (score 56, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (72.39) por encima de SMA50 (68.31).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 6.0%.
  - RSI 70: zona neutral.
**APP** (score 54, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (407.65) por encima de SMA50 (345.28).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 5.0%.
  - RSI 68: zona neutral.
**EW** (score 54, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (105.48) por encima de SMA50 (98.62).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 1.2%.
  - RSI 49: zona neutral.
**ZBH** (score 54, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (106.33) por encima de SMA50 (101.50).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -1.3%.
  - RSI 34: zona neutral.
**CMCSA** (score 53, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (25.61) por encima de SMA50 (24.02).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 0.8%.
  - RSI 48: zona neutral.
**MCD** (score 53, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (279.48) por encima de SMA50 (264.70).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 0.7%.
  - RSI 49: zona neutral.
**DLTR** (score 52, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (146.38) por encima de SMA50 (136.49).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -0.5%.
  - RSI 44: zona neutral.
**REGN** (score 52, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (997.66) por encima de SMA50 (910.49).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 2.8%.
  - RSI 61: zona neutral.
**CLX** (score 51, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (110.28) por encima de SMA50 (99.41).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -0.1%.
  - RSI 47: zona neutral.
**HAS** (score 30, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (114.55) por encima de SMA50 (112.52).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 4.5%.
  - RSI 64: zona neutral.
**ALL** (score 24, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (262.48) por encima de SMA50 (255.96).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -7.7%.
  - RSI 23: sobreventa, posible rebote.
**MAR** (score 21, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (418.23) por encima de SMA50 (406.68).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -7.2%.
  - RSI 34: zona neutral.
**TMO** (score 5, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (687.93) por encima de SMA50 (687.89).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -0.9%.
  - RSI 53: zona neutral.
**NCLH** (score 4, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (17.99) por encima de SMA50 (17.17).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -6.4%.
  - RSI 57: zona neutral.
**J** (score 1, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (150.32) por encima de SMA50 (149.30).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -5.1%.
  - RSI 48: zona neutral.
**CRL** (score 0, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (338.08) por encima de SMA50 (333.95).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -5.9%.
  - RSI 54: zona neutral.
**ON** (score -73, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (65.09) por debajo de SMA50 (69.85).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -7.0%.
  - RSI 53: zona neutral.
**BKR** (score -74, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (46.99) por debajo de SMA50 (50.51).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -9.6%.
  - RSI 42: zona neutral.
**EXPE** (score -74, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (246.03) por debajo de SMA50 (263.93).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -9.2%.
  - RSI 44: zona neutral.
**GEV** (score -74, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (747.15) por debajo de SMA50 (824.51).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -6.8%.
  - RSI 56: zona neutral.
**GOOG** (score -74, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (275.87) por debajo de SMA50 (297.01).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -9.0%.
  - RSI 44: zona neutral.
**FCX** (score -76, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (50.70) por debajo de SMA50 (59.36).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -9.0%.
  - RSI 49: zona neutral.
**FIX** (score -77, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (1139.40) por debajo de SMA50 (1242.51).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -7.9%.
  - RSI 55: zona neutral.
**GLW** (score -78, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (106.49) por debajo de SMA50 (119.22).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -8.4%.
  - RSI 55: zona neutral.
**ETN** (score -79, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (329.20) por debajo de SMA50 (359.07).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -10.9%.
  - RSI 48: zona neutral.
**INTC** (score -79, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (56.26) por debajo de SMA50 (70.46).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -11.1%.
  - RSI 49: zona neutral.
**HOOD** (score -79, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (68.61) por debajo de SMA50 (82.62).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -14.4%.
  - RSI 48: zona neutral.
**SMCI** (score -79, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (23.40) por debajo de SMA50 (29.08).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -10.0%.
  - RSI 49: zona neutral.
**DELL** (score -82, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (324.92) por debajo de SMA50 (394.42).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -9.6%.
  - RSI 56: zona neutral.
**VRT** (score -82, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (182.46) por debajo de SMA50 (201.16).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -10.8%.
  - RSI 54: zona neutral.
**BE** (score -88, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (184.53) por debajo de SMA50 (204.35).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -15.0%.
  - RSI 63: zona neutral.

---
_Generado automáticamente el 2026-12-16T20:01:52.427Z. Fuente de datos: Yahoo Finance (público, retrasado). No constituye asesoría financiera._
## Análisis cualitativo de cierre (agente con búsqueda web)

**Alerta activa:** se envió email de alerta porque JNJ (core, posición abierta) tiene un gatillo de venta activo en research-notes (payout ratio > 100% haría insostenible el dividendo). No hubo trades del satellite y el valor combinado subió ~0.5% hoy ($929.27 → $933.59).

Las búsquedas web no devolvieron un reporte confiable del cierre del 16/12/2026 (S&P 500 / Nasdaq): los resultados eran de fechas anteriores o sin fecha, así que no se atribuye el movimiento del día a ninguna causa específica. Contexto del propio reporte: régimen BAJISTA (SPY bajo SMA200), VIX 23.59 elevado y spread de crédito en estrés.

### Core (largo plazo)

- **XOM / CVX:** una nota de 24/7 Wall St (12/12/2026) dice que ambas tuvieron su peor día desde el "tariff crash", con crudo volátil por tensiones en Medio Oriente/Irán. Es coherente con las pérdidas no realizadas del core (XOM -17%, CVX -14%). No cambia el caso alcista sintetizado (P/E futuro bajo, consenso buy), pero refuerza el riesgo de depender del precio del petróleo. Noticia previa a hoy, no específica del 16/12.

### Satellite (técnico)

No se encontró noticia relevante y verificable de hoy para los tickers destacados (BIIB, CHTR, CPRT, PANW, TKO, DPZ, CVNA, APP, EW) ni para las posiciones abiertas.

### Fuentes

- [Exxon and Chevron Stock Just Had Their Worst Day Since the Tariff Crash](https://247wallst.com/investing/2026/12/12/exxon-and-chevron-stock-just-had-their-worst-day-since-the-tariff-crash/)
- [CNBC's Brian Sullivan: Oil Up 9.5% But Exxon and Chevron Barely Moved](https://www.aol.com/articles/cnbc-brian-sullivan-oil-9-164837805.html)

⚠️ Este análisis cualitativo es generado por un agente con búsqueda web, no está validado por backtest, y sigue siendo parte de una simulación 100% educativa — no es asesoría financiera real.
