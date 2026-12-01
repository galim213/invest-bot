# Reporte diario de inversión (simulado) — 2026-12-01

> ⚠️ **Simulación educativa con dinero ficticio.** No es asesoría financiera real ni una recomendación de inversión. No constituye asesoría financiera.

## Resumen combinado (core + satellite)

- Capital inicial total: $1000.00
- Valor total hoy: **$977.70**
- P&L acumulado: $-22.30 (-2.23%)
- Core (70%, largo plazo): $703.09 (+0.44%) | Satellite (30%, técnico): $274.61 (-8.46%)

**Régimen de mercado: ALCISTA** (benchmark vs su SMA200) — _solo informativo, no bloquea trades del satellite: lo probamos como filtro y empeoró el resultado fuera de muestra (ver validación multi-régimen)._

## Panorama de riesgo macro (contexto, no predicción)

- **VIX**: 19.32 — CALMA (Dentro del rango histórico normal.) Variación 10d: -5.2 pts.
- **Curva de rendimientos (10 años vs 3 meses)**: +0.85 pts — normal (sin inversión).
- **Spread de crédito (proxy HYG vs LQD, 20d)**: 0.01 pts — normal.
- **Índice dólar (DXY)**: 104.74 (variación 10d: +1.25)

## 🏛️ Core — largo plazo, dividendos (70% del capital)

Comprado una sola vez, en partes iguales, en empresas de calidad con dividendo real. No se tradea con señales técnicas diarias — la lógica acá es "ser dueño y aguantar", no "adivinar el próximo movimiento".

| Ticker | Sector | Shares | Costo prom. | Precio actual | Valor total | % del sleeve | P&L no realizado | Último dividendo (de la empresa) | Cobrado este año | Cobrado desde el inicio |
|---|---|---|---|---|---|---|---|---|---|---|
| JNJ | Health Care | 0.270 | $259.61 | $266.76 | $71.93 | 10.2% | $1.93 (+2.75%) | $1.3400/acción (2026-11-24) | $0.00 | $0.00 |
| PG | Consumer Staples | 0.442 | $158.20 | $171.78 | $76.01 | 10.8% | $6.01 (+8.58%) | $1.0890/acción (2026-10-23) | $0.00 | $0.00 |
| KO | Consumer Staples | 0.755 | $92.72 | $94.00 | $70.96 | 10.1% | $0.96 (+1.37%) | $0.5300/acción (2026-09-15) | $0.00 | $0.00 |
| XOM | Energy | 0.395 | $177.30 | $162.38 | $64.11 | 9.1% | $-5.89 (-8.42%) | $1.0700/acción (2026-11-16) | $0.00 | $0.00 |
| CVX | Energy | 0.311 | $224.78 | $213.68 | $66.54 | 9.5% | $-3.46 (-4.94%) | $1.7800/acción (2026-11-18) | $0.00 | $0.00 |
| JPM | Financials | 0.209 | $335.73 | $324.32 | $67.62 | 9.6% | $-2.38 (-3.40%) | $1.6500/acción (2026-10-06) | $0.00 | $0.00 |
| MSFT | Information Technology | 0.131 | $532.73 | $476.50 | $62.61 | 8.9% | $-7.39 (-10.56%) | $0.9800/acción (2026-11-19) | $0.00 | $0.00 |
| V | Financials | 0.172 | $406.96 | $426.04 | $73.28 | 10.4% | $3.28 (+4.69%) | $0.7800/acción (2026-11-10) | $0.00 | $0.00 |
| LMT | Industrials | 0.127 | $549.38 | $599.65 | $76.41 | 10.9% | $6.41 (+9.15%) | $3.4500/acción (2026-09-01) | $0.00 | $0.00 |
| TXN | Information Technology | 0.249 | $279.65 | $295.64 | $73.63 | 10.5% | $3.98 (+5.72%) | $1.5200/acción (2026-10-30) | $0.00 | $0.00 |

**Dividendos acumulados desde el inicio: $0.00**

## 🛰️ Satellite — técnico, corto/mediano plazo (30% del capital)

El motor multi-factor sobre el S&P 500 completo (SMA, momentum, RSI). ⚠️ Esta porción **no tiene edge validado fuera de muestra** — ver `GRADUATION_CRITERIA.md`. Es la parte de aprendizaje/experimentación, con riesgo acotado al 30% del capital.

| Ticker | Sector | Shares | Costo prom. | Precio actual | Valor total | % del sleeve | P&L no realizado |
|---|---|---|---|---|---|---|---|
| ISRG | Health Care | 0.221 | $438.48 | $416.13 | $92.09 | 33.5% | $-4.95 (-5.10%) |
| TMO | Health Care | 0.114 | $690.08 | $679.79 | $77.81 | 28.3% | $-1.18 (-1.49%) |
| CRL | Health Care | 0.062 | $339.66 | $342.92 | $21.30 | 7.8% | $0.20 (+0.96%) |
| MAR | Consumer Discretionary | 0.027 | $396.80 | $427.32 | $11.38 | 4.1% | $0.81 (+7.69%) |
| J | Industrials | 0.327 | $154.68 | $148.86 | $48.64 | 17.7% | $-1.90 (-3.76%) |
| ALL | Financials | 0.038 | $268.70 | $262.69 | $9.91 | 3.6% | $-0.23 (-2.24%) |

### Concentración y correlación (informativo)

- Posiciones: 6 · N efectivo por peso (1/HHI): **3.88**
- Correlación promedio entre posiciones (retornos diarios, últimas 60 ruedas): **0.19** → N efectivo ajustado por correlación: **2.53**
- Por sector: Health Care 73% · Industrials 19% · Consumer Discretionary 4% · Financials 4%

_Solo mide el riesgo; no cambia decisiones. Un tope sectorial y otras formas de diversificar ya se probaron y empeoraron el resultado fuera de muestra (ver `GRADUATION_CRITERIA.md`)._

### Movimientos ejecutados hoy

_No se ejecutaron movimientos hoy._

### Señales destacadas (top 15 + posiciones abiertas, de 503 tickers evaluados)

| Ticker | Sector | Score | Señal | Precio | Motivo principal |
|---|---|---|---|---|---|
| MRNA | Health Care | 82 | BUY | $240.75 | Tendencia de corto plazo alcista: SMA20 (229.62) por encima de SMA50 (216.94). |
| ARES | Financials | 69 | BUY | $138.09 | Tendencia de corto plazo alcista: SMA20 (133.02) por encima de SMA50 (124.83). |
| GPN | Financials | 69 | BUY | $94.06 | Tendencia de corto plazo alcista: SMA20 (93.50) por encima de SMA50 (87.85). |
| TTWO | Communication Services | 69 | BUY | $241.60 | Tendencia de corto plazo alcista: SMA20 (218.47) por encima de SMA50 (209.35). |
| EL | Consumer Staples | 68 | BUY | $116.47 | Tendencia de corto plazo alcista: SMA20 (108.68) por encima de SMA50 (103.72). |
| DIS | Communication Services | 67 | BUY | $131.49 | Tendencia de corto plazo alcista: SMA20 (120.71) por encima de SMA50 (113.02). |
| DD | Industrials | 65 | BUY | $157.84 | Tendencia de corto plazo alcista: SMA20 (151.60) por encima de SMA50 (140.03). |
| NCLH | Consumer Discretionary | 65 | BUY | $18.92 | Tendencia de corto plazo alcista: SMA20 (17.73) por encima de SMA50 (16.31). |
| ZBH | Health Care | 65 | BUY | $106.02 | Tendencia de corto plazo alcista: SMA20 (105.51) por encima de SMA50 (97.96). |
| RCL | Consumer Discretionary | 64 | BUY | $329.55 | Tendencia de corto plazo alcista: SMA20 (320.22) por encima de SMA50 (294.13). |
| TKO | Communication Services | 64 | BUY | $203.40 | Tendencia de corto plazo alcista: SMA20 (191.87) por encima de SMA50 (183.62). |
| CDW | Information Technology | 63 | BUY | $173.37 | Tendencia de corto plazo alcista: SMA20 (166.67) por encima de SMA50 (154.65). |
| MMM | Industrials | 62 | BUY | $190.32 | Tendencia de corto plazo alcista: SMA20 (185.38) por encima de SMA50 (174.50). |
| IR | Industrials | 62 | BUY | $87.75 | Tendencia de corto plazo alcista: SMA20 (83.81) por encima de SMA50 (79.81). |
| LOW | Consumer Discretionary | 62 | BUY | $237.69 | Tendencia de corto plazo alcista: SMA20 (227.86) por encima de SMA50 (206.37). |
| MAR | Consumer Discretionary | 52 | BUY | $427.32 | Tendencia de corto plazo alcista: SMA20 (420.03) por encima de SMA50 (392.71). |
| CRL | Health Care | 49 | BUY | $342.92 | Tendencia de corto plazo alcista: SMA20 (336.30) por encima de SMA50 (323.46). |
| ALL | Financials | 40 | BUY | $262.69 | Tendencia de corto plazo alcista: SMA20 (264.70) por encima de SMA50 (248.44). |
| J | Industrials | 34 | HOLD | $148.86 | Tendencia de corto plazo alcista: SMA20 (153.99) por encima de SMA50 (147.01). |
| TMO | Health Care | 28 | HOLD | $679.79 | Tendencia de corto plazo alcista: SMA20 (694.13) por encima de SMA50 (683.45). |
| ISRG | Health Care | 0 | HOLD | $416.13 | Tendencia de corto plazo alcista: SMA20 (436.82) por encima de SMA50 (428.25). |
| ADI | Information Technology | -54 | SELL | $368.88 | Tendencia de corto plazo bajista: SMA20 (375.88) por debajo de SMA50 (393.33). |
| CEG | Utilities | -54 | SELL | $252.61 | Tendencia de corto plazo bajista: SMA20 (256.83) por debajo de SMA50 (263.87). |
| NWS | Communication Services | -54 | SELL | $28.50 | Tendencia de corto plazo bajista: SMA20 (29.37) por debajo de SMA50 (31.14). |
| NWSA | Communication Services | -55 | SELL | $25.80 | Tendencia de corto plazo bajista: SMA20 (26.56) por debajo de SMA50 (28.26). |
| FCX | Materials | -57 | SELL | $52.37 | Tendencia de corto plazo bajista: SMA20 (55.15) por debajo de SMA50 (63.78). |
| IBKR | Financials | -57 | SELL | $76.28 | Tendencia de corto plazo bajista: SMA20 (77.12) por debajo de SMA50 (81.99). |
| ADM | Consumer Staples | -58 | SELL | $67.96 | Tendencia de corto plazo bajista: SMA20 (68.69) por debajo de SMA50 (75.34). |
| BG | Consumer Staples | -63 | SELL | $92.32 | Tendencia de corto plazo bajista: SMA20 (94.62) por debajo de SMA50 (100.37). |
| COIN | Financials | -64 | SELL | $110.33 | Tendencia de corto plazo bajista: SMA20 (121.18) por debajo de SMA50 (154.57). |
| FIS | Financials | -64 | SELL | $26.64 | Tendencia de corto plazo bajista: SMA20 (28.49) por debajo de SMA50 (32.64). |
| TPL | Energy | -67 | SELL | $275.40 | Tendencia de corto plazo bajista: SMA20 (278.00) por debajo de SMA50 (316.78). |
| SNDK | Information Technology | -68 | SELL | $91.85 | Tendencia de corto plazo bajista: SMA20 (123.41) por debajo de SMA50 (168.44). |
| NOW | Information Technology | -69 | SELL | $89.89 | Tendencia de corto plazo bajista: SMA20 (96.93) por debajo de SMA50 (122.14). |
| CRM | Information Technology | -70 | SELL | $194.15 | Tendencia de corto plazo bajista: SMA20 (204.64) por debajo de SMA50 (223.27). |
| ORCL | Information Technology | -71 | SELL | $109.03 | Tendencia de corto plazo bajista: SMA20 (115.66) por debajo de SMA50 (127.58). |

#### Detalle de razonamiento (señales destacadas)

**MRNA** (score 82, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (229.62) por encima de SMA50 (216.94).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 11.8%.
  - RSI 46: zona neutral.
**ARES** (score 69, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (133.02) por encima de SMA50 (124.83).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 6.1%.
  - RSI 48: zona neutral.
**GPN** (score 69, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (93.50) por encima de SMA50 (87.85).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 4.7%.
  - RSI 41: zona neutral.
**TTWO** (score 69, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (218.47) por encima de SMA50 (209.35).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 13.2%.
  - RSI 59: zona neutral.
**EL** (score 68, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (108.68) por encima de SMA50 (103.72).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 7.6%.
  - RSI 55: zona neutral.
**DIS** (score 67, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (120.71) por encima de SMA50 (113.02).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 10.8%.
  - RSI 72: sobrecompra, riesgo de corrección.
**DD** (score 65, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (151.60) por encima de SMA50 (140.03).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 5.6%.
  - RSI 53: zona neutral.
**NCLH** (score 65, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (17.73) por encima de SMA50 (16.31).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 5.7%.
  - RSI 53: zona neutral.
**ZBH** (score 65, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (105.51) por encima de SMA50 (97.96).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 4.5%.
  - RSI 47: zona neutral.
**RCL** (score 64, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (320.22) por encima de SMA50 (294.13).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 3.7%.
  - RSI 45: zona neutral.
**TKO** (score 64, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (191.87) por encima de SMA50 (183.62).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 6.9%.
  - RSI 54: zona neutral.
**CDW** (score 63, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (166.67) por encima de SMA50 (154.65).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 5.0%.
  - RSI 53: zona neutral.
**MMM** (score 62, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (185.38) por encima de SMA50 (174.50).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 4.8%.
  - RSI 53: zona neutral.
**IR** (score 62, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (83.81) por encima de SMA50 (79.81).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 5.2%.
  - RSI 55: zona neutral.
**LOW** (score 62, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (227.86) por encima de SMA50 (206.37).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 5.7%.
  - RSI 58: zona neutral.
**MAR** (score 52, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (420.03) por encima de SMA50 (392.71).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 0.6%.
  - RSI 50: zona neutral.
**CRL** (score 49, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (336.30) por encima de SMA50 (323.46).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 2.2%.
  - RSI 48: zona neutral.
**ALL** (score 40, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (264.70) por encima de SMA50 (248.44).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -2.5%.
  - RSI 54: zona neutral.
**J** (score 34, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (153.99) por encima de SMA50 (147.01).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -6.9%.
  - RSI 39: zona neutral.
**TMO** (score 28, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (694.13) por encima de SMA50 (683.45).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -1.7%.
  - RSI 33: zona neutral.
**ISRG** (score 0, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (436.82) por encima de SMA50 (428.25).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -4.9%.
  - RSI 36: zona neutral.
**ADI** (score -54, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (375.88) por debajo de SMA50 (393.33).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -3.7%.
  - RSI 45: zona neutral.
**CEG** (score -54, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (256.83) por debajo de SMA50 (263.87).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -9.1%.
  - RSI 43: zona neutral.
**NWS** (score -54, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (29.37) por debajo de SMA50 (31.14).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -3.6%.
  - RSI 39: zona neutral.
**NWSA** (score -55, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (26.56) por debajo de SMA50 (28.26).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -3.2%.
  - RSI 42: zona neutral.
**FCX** (score -57, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (55.15) por debajo de SMA50 (63.78).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -5.1%.
  - RSI 36: zona neutral.
**IBKR** (score -57, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (77.12) por debajo de SMA50 (81.99).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -2.7%.
  - RSI 48: zona neutral.
**ADM** (score -58, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (68.69) por debajo de SMA50 (75.34).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -3.0%.
  - RSI 48: zona neutral.
**BG** (score -63, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (94.62) por debajo de SMA50 (100.37).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -6.1%.
  - RSI 41: zona neutral.
**COIN** (score -64, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (121.18) por debajo de SMA50 (154.57).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -7.9%.
  - RSI 33: zona neutral.
**FIS** (score -64, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (28.49) por debajo de SMA50 (32.64).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -5.9%.
  - RSI 43: zona neutral.
**TPL** (score -67, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (278.00) por debajo de SMA50 (316.78).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -5.7%.
  - RSI 50: zona neutral.
**SNDK** (score -68, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (123.41) por debajo de SMA50 (168.44).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -12.0%.
  - RSI 30: sobreventa, posible rebote.
**NOW** (score -69, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (96.93) por debajo de SMA50 (122.14).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -9.5%.
  - RSI 34: zona neutral.
**CRM** (score -70, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (204.64) por debajo de SMA50 (223.27).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -9.6%.
  - RSI 35: zona neutral.
**ORCL** (score -71, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (115.66) por debajo de SMA50 (127.58).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -8.4%.
  - RSI 43: zona neutral.

---
_Generado automáticamente el 2026-12-01T20:07:25.587Z. Fuente de datos: Yahoo Finance (público, retrasado). No constituye asesoría financiera._
## Análisis cualitativo de cierre (agente con búsqueda web)

Las búsquedas no devolvieron un cierre oficial confirmado de hoy (2026-12-01). Los reportes intradía disponibles apuntan a una rueda alcista liderada por tecnología (Nvidia +3-5%, el S&P 500 subiendo ~0,4-0,9% y el Nasdaq ~0,5-1,2%) tras el peor noviembre desde 2008 y con el testimonio de Jensen Huang en Washington. Son datos intradía y las fuentes difieren entre sí; no se pudo verificar el cierre final.

### Core (largo plazo)
No se encontró noticia relevante y fechada de hoy para JNJ, PG, KO, XOM, CVX, JPM, MSFT, V, LMT ni TXN, así que no se comenta ninguno. Nota del sistema: JNJ tiene un gatillo de venta activo en research-notes (payout ratio por encima del 100% haría insostenible el dividendo); se envió alerta por email.

### Satellite (técnico)
Tampoco se encontró noticia fechada de hoy para los tickers destacados del satellite, así que no se menciona ninguno.

### Fuentes
- [US Markets Today: Nasdaq Jumps 1.45%, Dow Rises](https://hdfcsky.com/news/nasdaq-rises-1-45percent-as-ai-rebound-drives-us-markets-higher-at-close-december-1-2026)
- [S&P 500 Climbs 0.82% at Midday as Nasdaq Leads December Open](https://247wallst.com/cards/ai-names-are-doing-the-heavy-lifting-again-with-the-nasdaq-gspc-market-bell-01m8s8x3aeje0fxfn3qj91e3kx)
- [Stock Market Today: Dow Flat, S&P 500 Up 0.37%, Nasdaq Gains 0.53% as Nvidia Leads Chip Rebound](https://aroundprague.cz/en/news/us/stock-market-today-dow-flat-s-p-500-up-0-37-nasdaq-gains-0-53-as-nvidia-leads)

⚠️ Este análisis cualitativo es generado por un agente con búsqueda web, no está validado por backtest, y sigue siendo parte de una simulación 100% educativa — no es asesoría financiera real.
