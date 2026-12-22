# Reporte diario de inversión (simulado) — 2026-12-22

> ⚠️ **Simulación educativa con dinero ficticio.** No es asesoría financiera real ni una recomendación de inversión. No constituye asesoría financiera.

## Resumen combinado (core + satellite)

- Capital inicial total: $1000.00
- Valor total hoy: **$970.89**
- P&L acumulado: $-29.11 (-2.91%)
- Core (70%, largo plazo): $693.73 (-0.90%) | Satellite (30%, técnico): $277.16 (-7.61%)

**Régimen de mercado: BAJISTA** (benchmark vs su SMA200) — _solo informativo, no bloquea trades del satellite: lo probamos como filtro y empeoró el resultado fuera de muestra (ver validación multi-régimen)._

## Panorama de riesgo macro (contexto, no predicción)

- **VIX**: 17.62 — CALMA (Dentro del rango histórico normal.) Variación 10d: -3.1 pts.
- **Curva de rendimientos (10 años vs 3 meses)**: +0.69 pts — normal (sin inversión).
- **Spread de crédito (proxy HYG vs LQD, 20d)**: 0.36 pts — normal.
- **Índice dólar (DXY)**: 106.10 (variación 10d: +1.45)

## 🏛️ Core — largo plazo, dividendos (70% del capital)

Comprado una sola vez, en partes iguales, en empresas de calidad con dividendo real. No se tradea con señales técnicas diarias — la lógica acá es "ser dueño y aguantar", no "adivinar el próximo movimiento".

| Ticker | Sector | Shares | Costo prom. | Precio actual | Valor total | % del sleeve | P&L no realizado | Último dividendo (de la empresa) | Cobrado este año | Cobrado desde el inicio |
|---|---|---|---|---|---|---|---|---|---|---|
| JNJ | Health Care | 0.270 | $259.61 | $254.71 | $68.68 | 9.9% | $-1.32 (-1.89%) | $1.3400/acción (2026-11-24) | $0.00 | $0.00 |
| PG | Consumer Staples | 0.442 | $158.20 | $174.19 | $77.08 | 11.1% | $7.08 (+10.11%) | $1.0890/acción (2026-10-23) | $0.00 | $0.00 |
| KO | Consumer Staples | 0.755 | $92.72 | $93.36 | $70.48 | 10.2% | $0.48 (+0.69%) | $0.5300/acción (2026-12-01) | $0.00 | $0.00 |
| XOM | Energy | 0.395 | $177.30 | $158.85 | $62.71 | 9.0% | $-7.29 (-10.41%) | $1.0700/acción (2026-11-16) | $0.00 | $0.00 |
| CVX | Energy | 0.311 | $224.78 | $208.39 | $64.90 | 9.4% | $-5.10 (-7.29%) | $1.7800/acción (2026-11-18) | $0.00 | $0.00 |
| JPM | Financials | 0.209 | $335.73 | $307.23 | $64.06 | 9.2% | $-5.94 (-8.49%) | $1.6500/acción (2026-10-06) | $0.00 | $0.00 |
| MSFT | Information Technology | 0.131 | $532.73 | $457.20 | $60.08 | 8.7% | $-9.92 (-14.18%) | $0.9800/acción (2026-11-19) | $0.00 | $0.00 |
| V | Financials | 0.172 | $406.96 | $437.31 | $75.22 | 10.8% | $5.22 (+7.46%) | $0.7800/acción (2026-11-10) | $0.00 | $0.00 |
| LMT | Industrials | 0.127 | $549.38 | $614.92 | $78.35 | 11.3% | $8.35 (+11.93%) | $3.6000/acción (2026-12-01) | $0.00 | $0.00 |
| TXN | Information Technology | 0.249 | $279.65 | $289.80 | $72.18 | 10.4% | $2.53 (+3.63%) | $1.5200/acción (2026-10-30) | $0.00 | $0.00 |

**Dividendos acumulados desde el inicio: $0.00**

## 🛰️ Satellite — técnico, corto/mediano plazo (30% del capital)

El motor multi-factor sobre el S&P 500 completo (SMA, momentum, RSI). ⚠️ Esta porción **no tiene edge validado fuera de muestra** — ver `GRADUATION_CRITERIA.md`. Es la parte de aprendizaje/experimentación, con riesgo acotado al 30% del capital.

| Ticker | Sector | Shares | Costo prom. | Precio actual | Valor total | % del sleeve | P&L no realizado |
|---|---|---|---|---|---|---|---|
| TMO | Health Care | 0.114 | $690.08 | $717.64 | $82.14 | 29.6% | $3.15 (+3.99%) |
| CRL | Health Care | 0.062 | $339.66 | $347.61 | $21.60 | 7.8% | $0.49 (+2.34%) |
| MAR | Consumer Discretionary | 0.027 | $396.80 | $399.61 | $10.64 | 3.8% | $0.07 (+0.71%) |
| J | Industrials | 0.327 | $154.68 | $145.52 | $47.55 | 17.2% | $-2.99 (-5.92%) |
| ALL | Financials | 0.038 | $268.70 | $258.65 | $9.76 | 3.5% | $-0.38 (-3.74%) |
| CVNA | Consumer Discretionary | 0.566 | $76.03 | $80.89 | $45.81 | 16.5% | $2.75 (+6.39%) |
| NCLH | Consumer Discretionary | 1.385 | $18.98 | $18.44 | $25.54 | 9.2% | $-0.75 (-2.85%) |
| APP | Communication Services | 0.023 | $439.25 | $494.22 | $11.44 | 4.1% | $1.27 (+12.51%) |

### Concentración y correlación (informativo)

- Posiciones: 8 · N efectivo por peso (1/HHI): **5.15**
- Correlación promedio entre posiciones (retornos diarios, últimas 60 ruedas): **0.21** → N efectivo ajustado por correlación: **2.74**
- Por sector: Health Care 41% · Consumer Discretionary 32% · Industrials 19% · Communication Services 4% · Financials 4%

_Solo mide el riesgo; no cambia decisiones. Un tope sectorial y otras formas de diversificar ya se probaron y empeoraron el resultado fuera de muestra (ver `GRADUATION_CRITERIA.md`)._

### Movimientos ejecutados hoy

_No se ejecutaron movimientos hoy._

### Señales destacadas (top 15 + posiciones abiertas, de 503 tickers evaluados)

| Ticker | Sector | Score | Señal | Precio | Motivo principal |
|---|---|---|---|---|---|
| APP | Communication Services | 68 | BUY | $494.22 | Tendencia de corto plazo alcista: SMA20 (429.89) por encima de SMA50 (361.83). |
| MPWR | Information Technology | 68 | BUY | $1415.81 | Tendencia de corto plazo alcista: SMA20 (1357.66) por encima de SMA50 (1304.04). |
| GNRC | Industrials | 65 | BUY | $221.60 | Tendencia de corto plazo alcista: SMA20 (218.00) por encima de SMA50 (203.88). |
| ANET | Information Technology | 64 | BUY | $225.70 | Tendencia de corto plazo alcista: SMA20 (196.24) por encima de SMA50 (188.01). |
| CSCO | Information Technology | 60 | HOLD | $129.78 | Tendencia de corto plazo alcista: SMA20 (113.10) por encima de SMA50 (106.93). |
| NCLH | Consumer Discretionary | 58 | BUY | $18.44 | Tendencia de corto plazo alcista: SMA20 (18.35) por encima de SMA50 (17.45). |
| TKO | Communication Services | 56 | BUY | $222.85 | Tendencia de corto plazo alcista: SMA20 (208.30) por encima de SMA50 (193.00). |
| MSI | Information Technology | 55 | BUY | $565.08 | Tendencia de corto plazo alcista: SMA20 (550.54) por encima de SMA50 (517.93). |
| FTNT | Information Technology | 54 | BUY | $195.77 | Tendencia de corto plazo alcista: SMA20 (166.75) por encima de SMA50 (155.41). |
| COHR | Information Technology | 53 | BUY | $245.83 | Tendencia de corto plazo alcista: SMA20 (248.92) por encima de SMA50 (232.26). |
| CVNA | Consumer Discretionary | 52 | BUY | $80.89 | Tendencia de corto plazo alcista: SMA20 (74.76) por encima de SMA50 (69.70). |
| DRI | Consumer Discretionary | 50 | BUY | $243.28 | Tendencia de corto plazo alcista: SMA20 (238.53) por encima de SMA50 (228.84). |
| IDXX | Health Care | 50 | BUY | $723.40 | Tendencia de corto plazo alcista: SMA20 (711.73) por encima de SMA50 (660.94). |
| PANW | Information Technology | 50 | BUY | $492.07 | Tendencia de corto plazo alcista: SMA20 (436.77) por encima de SMA50 (385.23). |
| PWR | Industrials | 49 | BUY | $655.74 | Tendencia de corto plazo alcista: SMA20 (624.17) por encima de SMA50 (609.37). |
| CRL | Health Care | 30 | HOLD | $347.61 | Tendencia de corto plazo alcista: SMA20 (341.49) por encima de SMA50 (337.55). |
| ALL | Financials | 13 | HOLD | $258.65 | Tendencia de corto plazo alcista: SMA20 (260.61) por encima de SMA50 (258.19). |
| MAR | Consumer Discretionary | 12 | HOLD | $399.61 | Tendencia de corto plazo alcista: SMA20 (415.22) por encima de SMA50 (409.70). |
| TMO | Health Care | 10 | HOLD | $717.64 | Tendencia de corto plazo alcista: SMA20 (694.37) por encima de SMA50 (692.57). |
| J | Industrials | -4 | HOLD | $145.52 | Tendencia de corto plazo bajista: SMA20 (148.38) por debajo de SMA50 (149.85). |
| DOW | Materials | -59 | SELL | $26.09 | Tendencia de corto plazo bajista: SMA20 (27.62) por debajo de SMA50 (29.83). |
| EXPE | Consumer Discretionary | -59 | SELL | $238.82 | Tendencia de corto plazo bajista: SMA20 (245.21) por debajo de SMA50 (261.40). |
| LRCX | Information Technology | -60 | SELL | $179.54 | Tendencia de corto plazo bajista: SMA20 (190.67) por debajo de SMA50 (216.97). |
| LEN | Consumer Discretionary | -60 | SELL | $62.58 | Tendencia de corto plazo bajista: SMA20 (75.71) por debajo de SMA50 (80.33). |
| NWSA | Communication Services | -60 | SELL | $26.50 | Tendencia de corto plazo bajista: SMA20 (26.14) por debajo de SMA50 (27.49). |
| CRM | Information Technology | -60 | SELL | $154.40 | Tendencia de corto plazo bajista: SMA20 (175.27) por debajo de SMA50 (204.13). |
| TWLO | Information Technology | -60 | SELL | $173.18 | Tendencia de corto plazo bajista: SMA20 (180.31) por debajo de SMA50 (208.40). |
| EBAY | Consumer Discretionary | -61 | SELL | $101.79 | Tendencia de corto plazo bajista: SMA20 (106.05) por debajo de SMA50 (114.44). |
| NVR | Consumer Discretionary | -61 | SELL | $4849.30 | Tendencia de corto plazo bajista: SMA20 (5421.47) por debajo de SMA50 (5716.47). |
| SNDK | Information Technology | -61 | SELL | $85.63 | Tendencia de corto plazo bajista: SMA20 (89.30) por debajo de SMA50 (117.07). |
| ADBE | Information Technology | -62 | SELL | $204.78 | Tendencia de corto plazo bajista: SMA20 (214.16) por debajo de SMA50 (232.03). |
| AMAT | Information Technology | -62 | SELL | $298.72 | Tendencia de corto plazo bajista: SMA20 (317.79) por debajo de SMA50 (355.78). |
| LYB | Materials | -62 | SELL | $47.35 | Tendencia de corto plazo bajista: SMA20 (51.61) por debajo de SMA50 (57.90). |
| PFG | Financials | -64 | SELL | $97.09 | Tendencia de corto plazo bajista: SMA20 (102.36) por debajo de SMA50 (106.95). |
| NOW | Information Technology | -66 | SELL | $78.08 | Tendencia de corto plazo bajista: SMA20 (83.79) por debajo de SMA50 (105.48). |

#### Detalle de razonamiento (señales destacadas)

**APP** (score 68, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (429.89) por encima de SMA50 (361.83).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 14.0%.
  - RSI 70: sobrecompra, riesgo de corrección.
**MPWR** (score 68, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (1357.66) por encima de SMA50 (1304.04).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 9.0%.
  - RSI 52: zona neutral.
**GNRC** (score 65, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (218.00) por encima de SMA50 (203.88).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 4.2%.
  - RSI 46: zona neutral.
**ANET** (score 64, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (196.24) por encima de SMA50 (188.01).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 16.6%.
  - RSI 69: zona neutral.
**CSCO** (score 60, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (113.10) por encima de SMA50 (106.93).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 10.9%.
  - RSI 84: sobrecompra, riesgo de corrección.
  - Compra bloqueada por sobrecompra extrema (RSI 84 >= 80): se espera una corrección antes de entrar.
**NCLH** (score 58, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (18.35) por encima de SMA50 (17.45).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 1.6%.
  - RSI 45: zona neutral.
**TKO** (score 56, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (208.30) por encima de SMA50 (193.00).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 6.0%.
  - RSI 69: zona neutral.
**MSI** (score 55, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (550.54) por encima de SMA50 (517.93).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 2.4%.
  - RSI 54: zona neutral.
**FTNT** (score 54, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (166.75) por encima de SMA50 (155.41).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 6.1%.
  - RSI 73: sobrecompra, riesgo de corrección.
**COHR** (score 53, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (248.92) por encima de SMA50 (232.26).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: 6.7%.
  - RSI 46: zona neutral.
**CVNA** (score 52, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (74.76) por encima de SMA50 (69.70).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 4.4%.
  - RSI 69: zona neutral.
**DRI** (score 50, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (238.53) por encima de SMA50 (228.84).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 1.5%.
  - RSI 48: zona neutral.
**IDXX** (score 50, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (711.73) por encima de SMA50 (660.94).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 0.1%.
  - RSI 51: zona neutral.
**PANW** (score 50, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (436.77) por encima de SMA50 (385.23).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 4.4%.
  - RSI 72: sobrecompra, riesgo de corrección.
**PWR** (score 49, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (624.17) por encima de SMA50 (609.37).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 5.6%.
  - RSI 45: zona neutral.
**CRL** (score 30, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (341.49) por encima de SMA50 (337.55).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 1.7%.
  - RSI 41: zona neutral.
**ALL** (score 13, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (260.61) por encima de SMA50 (258.19).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -3.0%.
  - RSI 42: zona neutral.
**MAR** (score 12, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (415.22) por encima de SMA50 (409.70).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -7.5%.
  - RSI 27: sobreventa, posible rebote.
**TMO** (score 10, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (694.37) por encima de SMA50 (692.57).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 0.6%.
  - RSI 55: zona neutral.
**J** (score -4, señal HOLD)
  - Tendencia de corto plazo bajista: SMA20 (148.38) por debajo de SMA50 (149.85).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -4.7%.
  - RSI 37: zona neutral.
**DOW** (score -59, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (27.62) por debajo de SMA50 (29.83).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -8.0%.
  - RSI 24: sobreventa, posible rebote.
**EXPE** (score -59, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (245.21) por debajo de SMA50 (261.40).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -5.1%.
  - RSI 40: zona neutral.
**LRCX** (score -60, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (190.67) por debajo de SMA50 (216.97).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -5.0%.
  - RSI 41: zona neutral.
**LEN** (score -60, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (75.71) por debajo de SMA50 (80.33).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -18.0%.
  - RSI 15: sobreventa, posible rebote.
**NWSA** (score -60, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (26.14) por debajo de SMA50 (27.49).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -2.1%.
  - RSI 57: zona neutral.
**CRM** (score -60, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (175.27) por debajo de SMA50 (204.13).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -15.6%.
  - RSI 12: sobreventa, posible rebote.
**TWLO** (score -60, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (180.31) por debajo de SMA50 (208.40).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -6.1%.
  - RSI 35: zona neutral.
**EBAY** (score -61, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (106.05) por debajo de SMA50 (114.44).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -5.9%.
  - RSI 39: zona neutral.
**NVR** (score -61, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (5421.47) por debajo de SMA50 (5716.47).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -11.1%.
  - RSI 18: sobreventa, posible rebote.
**SNDK** (score -61, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (89.30) por debajo de SMA50 (117.07).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -4.4%.
  - RSI 47: zona neutral.
**ADBE** (score -62, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (214.16) por debajo de SMA50 (232.03).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -7.2%.
  - RSI 34: zona neutral.
**AMAT** (score -62, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (317.79) por debajo de SMA50 (355.78).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -5.6%.
  - RSI 41: zona neutral.
**LYB** (score -62, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (51.61) por debajo de SMA50 (57.90).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -10.7%.
  - RSI 20: sobreventa, posible rebote.
**PFG** (score -64, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (102.36) por debajo de SMA50 (106.95).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -10.4%.
  - RSI 32: zona neutral.
**NOW** (score -66, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (83.79) por debajo de SMA50 (105.48).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -9.4%.
  - RSI 30: sobreventa, posible rebote.

---
_Generado automáticamente el 2026-12-22T20:01:53.293Z. Fuente de datos: Yahoo Finance (público, retrasado). No constituye asesoría financiera._
## Análisis cualitativo de cierre (agente con búsqueda web)

Las búsquedas web no devolvieron cobertura verificable de noticias del 22/12/2026: los resultados eran de 2025 o de otras fechas de 2026, así que no se atribuye el movimiento del día a ninguna causa concreta. Lo único medible: el valor combinado quedó en $970.89 (cambio diario ≈ +0.04%) con régimen BAJISTA (SPY bajo SMA200) y VIX en calma (17.62).

### Core (largo plazo)
- **JNJ**: no se encontró noticia del día. Se mantiene el veredicto NEUTRAL de research-notes: payout 80% y gatillo de venta vigente (si el payout supera 100%, el dividendo no sería sostenible). Se envió alerta por email por este gatillo.

### Satellite (técnico)
Sin noticia relevante verificada para los tickers destacados; no se menciona ninguno.

### Fuentes
- [Stock Market Today, Dec. 22 (Yahoo Finance; corresponde a 2025, no verificado para 2026)](https://finance.yahoo.com/news/stock-market-today-dec-22-223050501.html)

⚠️ Este análisis cualitativo es generado por un agente con búsqueda web, no está validado por backtest, y sigue siendo parte de una simulación 100% educativa — no es asesoría financiera real.
