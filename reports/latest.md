# Reporte diario de inversión (simulado) — 2026-12-07

> ⚠️ **Simulación educativa con dinero ficticio.** No es asesoría financiera real ni una recomendación de inversión. No constituye asesoría financiera.

## Resumen combinado (core + satellite)

- Capital inicial total: $1000.00
- Valor total hoy: **$979.71**
- P&L acumulado: $-20.29 (-2.03%)
- Core (70%, largo plazo): $699.72 (-0.04%) | Satellite (30%, técnico): $280.00 (-6.67%)

**Régimen de mercado: BAJISTA** (benchmark vs su SMA200) — _solo informativo, no bloquea trades del satellite: lo probamos como filtro y empeoró el resultado fuera de muestra (ver validación multi-régimen)._

## Panorama de riesgo macro (contexto, no predicción)

- **VIX**: 23.92 — ELEVADO (Por encima del promedio histórico (~15-20).) Variación 10d: -2.4 pts.
- **Curva de rendimientos (10 años vs 3 meses)**: +0.78 pts — normal (sin inversión).
- **Spread de crédito (proxy HYG vs LQD, 20d)**: -0.11 pts — normal.
- **Índice dólar (DXY)**: 104.65 (variación 10d: +0.33)

## 🏛️ Core — largo plazo, dividendos (70% del capital)

Comprado una sola vez, en partes iguales, en empresas de calidad con dividendo real. No se tradea con señales técnicas diarias — la lógica acá es "ser dueño y aguantar", no "adivinar el próximo movimiento".

| Ticker | Sector | Shares | Costo prom. | Precio actual | Valor total | % del sleeve | P&L no realizado | Último dividendo (de la empresa) | Cobrado este año | Cobrado desde el inicio |
|---|---|---|---|---|---|---|---|---|---|---|
| JNJ | Health Care | 0.270 | $259.61 | $267.47 | $72.12 | 10.3% | $2.12 (+3.02%) | $1.3400/acción (2026-11-24) | $0.00 | $0.00 |
| PG | Consumer Staples | 0.442 | $158.20 | $176.90 | $78.28 | 11.2% | $8.28 (+11.82%) | $1.0890/acción (2026-10-23) | $0.00 | $0.00 |
| KO | Consumer Staples | 0.755 | $92.72 | $96.43 | $72.79 | 10.4% | $2.79 (+3.99%) | $0.5300/acción (2026-12-01) | $0.00 | $0.00 |
| XOM | Energy | 0.395 | $177.30 | $162.26 | $64.06 | 9.2% | $-5.94 (-8.49%) | $1.0700/acción (2026-11-16) | $0.00 | $0.00 |
| CVX | Energy | 0.311 | $224.78 | $212.08 | $66.05 | 9.4% | $-3.95 (-5.65%) | $1.7800/acción (2026-11-18) | $0.00 | $0.00 |
| JPM | Financials | 0.209 | $335.73 | $314.16 | $65.50 | 9.4% | $-4.50 (-6.42%) | $1.6500/acción (2026-10-06) | $0.00 | $0.00 |
| MSFT | Information Technology | 0.131 | $532.73 | $453.38 | $59.57 | 8.5% | $-10.43 (-14.90%) | $0.9800/acción (2026-11-19) | $0.00 | $0.00 |
| V | Financials | 0.172 | $406.96 | $434.12 | $74.67 | 10.7% | $4.67 (+6.67%) | $0.7800/acción (2026-11-10) | $0.00 | $0.00 |
| LMT | Industrials | 0.127 | $549.38 | $616.09 | $78.50 | 11.2% | $8.50 (+12.14%) | $3.6000/acción (2026-12-01) | $0.00 | $0.00 |
| TXN | Information Technology | 0.249 | $279.65 | $273.74 | $68.18 | 9.7% | $-1.47 (-2.11%) | $1.5200/acción (2026-10-30) | $0.00 | $0.00 |

**Dividendos acumulados desde el inicio: $0.00**

## 🛰️ Satellite — técnico, corto/mediano plazo (30% del capital)

El motor multi-factor sobre el S&P 500 completo (SMA, momentum, RSI). ⚠️ Esta porción **no tiene edge validado fuera de muestra** — ver `GRADUATION_CRITERIA.md`. Es la parte de aprendizaje/experimentación, con riesgo acotado al 30% del capital.

| Ticker | Sector | Shares | Costo prom. | Precio actual | Valor total | % del sleeve | P&L no realizado |
|---|---|---|---|---|---|---|---|
| ISRG | Health Care | 0.221 | $438.48 | $418.12 | $92.53 | 33.0% | $-4.51 (-4.64%) |
| TMO | Health Care | 0.114 | $690.08 | $711.09 | $81.39 | 29.1% | $2.40 (+3.04%) |
| CRL | Health Care | 0.062 | $339.66 | $346.24 | $21.51 | 7.7% | $0.41 (+1.94%) |
| MAR | Consumer Discretionary | 0.027 | $396.80 | $424.25 | $11.30 | 4.0% | $0.73 (+6.92%) |
| J | Industrials | 0.327 | $154.68 | $151.96 | $49.66 | 17.7% | $-0.89 (-1.76%) |
| ALL | Financials | 0.038 | $268.70 | $268.68 | $10.14 | 3.6% | $-0.00 (-0.01%) |

### Concentración y correlación (informativo)

- Posiciones: 6 · N efectivo por peso (1/HHI): **3.87**
- Correlación promedio entre posiciones (retornos diarios, últimas 60 ruedas): **0.16** → N efectivo ajustado por correlación: **2.65**
- Por sector: Health Care 73% · Industrials 19% · Consumer Discretionary 4% · Financials 4%

_Solo mide el riesgo; no cambia decisiones. Un tope sectorial y otras formas de diversificar ya se probaron y empeoraron el resultado fuera de muestra (ver `GRADUATION_CRITERIA.md`)._

### Movimientos ejecutados hoy

_No se ejecutaron movimientos hoy._

### Señales destacadas (top 15 + posiciones abiertas, de 503 tickers evaluados)

| Ticker | Sector | Score | Señal | Precio | Motivo principal |
|---|---|---|---|---|---|
| NCLH | Consumer Discretionary | 79 | BUY | $18.16 | Tendencia de corto plazo alcista: SMA20 (17.90) por encima de SMA50 (16.67). |
| GWW | Industrials | 78 | BUY | $1471.35 | Tendencia de corto plazo alcista: SMA20 (1447.26) por encima de SMA50 (1376.84). |
| RCL | Consumer Discretionary | 77 | BUY | $325.54 | Tendencia de corto plazo alcista: SMA20 (321.43) por encima de SMA50 (301.60). |
| CVNA | Consumer Discretionary | 76 | BUY | $74.52 | Tendencia de corto plazo alcista: SMA20 (70.94) por encima de SMA50 (66.39). |
| MSCI | Financials | 76 | BUY | $660.73 | Tendencia de corto plazo alcista: SMA20 (645.01) por encima de SMA50 (609.60). |
| CPAY | Financials | 74 | BUY | $465.33 | Tendencia de corto plazo alcista: SMA20 (454.55) por encima de SMA50 (424.59). |
| TTWO | Communication Services | 73 | BUY | $233.25 | Tendencia de corto plazo alcista: SMA20 (223.58) por encima de SMA50 (211.71). |
| UPS | Industrials | 73 | BUY | $116.82 | Tendencia de corto plazo alcista: SMA20 (112.14) por encima de SMA50 (103.89). |
| CDW | Information Technology | 72 | BUY | $184.54 | Tendencia de corto plazo alcista: SMA20 (171.23) por encima de SMA50 (157.78). |
| EL | Consumer Staples | 72 | BUY | $113.43 | Tendencia de corto plazo alcista: SMA20 (110.05) por encima de SMA50 (105.19). |
| NDAQ | Financials | 72 | BUY | $112.39 | Tendencia de corto plazo alcista: SMA20 (108.14) por encima de SMA50 (101.97). |
| ARES | Financials | 71 | BUY | $132.94 | Tendencia de corto plazo alcista: SMA20 (133.70) por encima de SMA50 (126.00). |
| CLX | Consumer Staples | 71 | BUY | $113.57 | Tendencia de corto plazo alcista: SMA20 (108.68) por encima de SMA50 (94.95). |
| GEN | Information Technology | 71 | BUY | $31.62 | Tendencia de corto plazo alcista: SMA20 (30.37) por encima de SMA50 (26.97). |
| NXPI | Information Technology | 71 | BUY | $260.23 | Tendencia de corto plazo alcista: SMA20 (258.24) por encima de SMA50 (248.16). |
| CRL | Health Care | 67 | BUY | $346.24 | Tendencia de corto plazo alcista: SMA20 (341.55) por encima de SMA50 (329.14). |
| MAR | Consumer Discretionary | 63 | BUY | $424.25 | Tendencia de corto plazo alcista: SMA20 (421.37) por encima de SMA50 (398.67). |
| ALL | Financials | 54 | BUY | $268.68 | Tendencia de corto plazo alcista: SMA20 (265.50) por encima de SMA50 (251.59). |
| J | Industrials | 50 | BUY | $151.96 | Tendencia de corto plazo alcista: SMA20 (153.60) por encima de SMA50 (147.81). |
| TMO | Health Care | 36 | BUY | $711.09 | Tendencia de corto plazo alcista: SMA20 (695.87) por encima de SMA50 (686.13). |
| ISRG | Health Care | 8 | HOLD | $418.12 | Tendencia de corto plazo bajista: SMA20 (428.59) por debajo de SMA50 (429.74). |
| CRM | Information Technology | -37 | SELL | $179.91 | Tendencia de corto plazo bajista: SMA20 (197.16) por debajo de SMA50 (219.12). |
| OXY | Energy | -38 | SELL | $54.55 | Tendencia de corto plazo bajista: SMA20 (55.39) por debajo de SMA50 (58.31). |
| SNPS | Information Technology | -38 | SELL | $398.31 | Tendencia de corto plazo bajista: SMA20 (431.66) por debajo de SMA50 (452.84). |
| FANG | Energy | -39 | SELL | $180.57 | Tendencia de corto plazo bajista: SMA20 (179.79) por debajo de SMA50 (187.76). |
| FIS | Financials | -40 | SELL | $25.98 | Tendencia de corto plazo bajista: SMA20 (27.42) por debajo de SMA50 (31.95). |
| DVA | Health Care | -41 | SELL | $161.15 | Tendencia de corto plazo bajista: SMA20 (167.51) por debajo de SMA50 (176.65). |
| AMD | Information Technology | -43 | SELL | $425.96 | Tendencia de corto plazo bajista: SMA20 (478.08) por debajo de SMA50 (526.80). |
| ROST | Consumer Discretionary | -43 | SELL | $197.60 | Tendencia de corto plazo bajista: SMA20 (221.38) por debajo de SMA50 (227.51). |
| BG | Consumer Staples | -45 | SELL | $89.97 | Tendencia de corto plazo bajista: SMA20 (93.61) por debajo de SMA50 (98.94). |
| ADM | Consumer Staples | -46 | SELL | $65.51 | Tendencia de corto plazo bajista: SMA20 (68.00) por debajo de SMA50 (74.16). |
| NOW | Information Technology | -46 | SELL | $83.48 | Tendencia de corto plazo bajista: SMA20 (93.14) por debajo de SMA50 (118.05). |
| ADI | Information Technology | -51 | SELL | $339.03 | Tendencia de corto plazo bajista: SMA20 (368.71) por debajo de SMA50 (390.43). |
| COIN | Financials | -52 | SELL | $98.19 | Tendencia de corto plazo bajista: SMA20 (112.47) por debajo de SMA50 (146.58). |
| WSM | Consumer Discretionary | -60 | SELL | $188.56 | Tendencia de corto plazo bajista: SMA20 (225.39) por debajo de SMA50 (238.14). |
| ORCL | Information Technology | -62 | SELL | $93.26 | Tendencia de corto plazo bajista: SMA20 (111.89) por debajo de SMA50 (124.33). |

#### Detalle de razonamiento (señales destacadas)

**NCLH** (score 79, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (17.90) por encima de SMA50 (16.67).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 13.6%.
  - RSI 52: zona neutral.
**GWW** (score 78, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (1447.26) por encima de SMA50 (1376.84).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 8.4%.
  - RSI 45: zona neutral.
**RCL** (score 77, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (321.43) por encima de SMA50 (301.60).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 9.8%.
  - RSI 54: zona neutral.
**CVNA** (score 76, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (70.94) por encima de SMA50 (66.39).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 16.7%.
  - RSI 57: zona neutral.
**MSCI** (score 76, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (645.01) por encima de SMA50 (609.60).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 8.2%.
  - RSI 49: zona neutral.
**CPAY** (score 74, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (454.55) por encima de SMA50 (424.59).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 8.3%.
  - RSI 52: zona neutral.
**TTWO** (score 73, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (223.58) por encima de SMA50 (211.71).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 11.1%.
  - RSI 62: zona neutral.
**UPS** (score 73, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (112.14) por encima de SMA50 (103.89).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 10.0%.
  - RSI 61: zona neutral.
**CDW** (score 72, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (171.23) por encima de SMA50 (157.78).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 14.5%.
  - RSI 64: zona neutral.
**EL** (score 72, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (110.05) por encima de SMA50 (105.19).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 14.4%.
  - RSI 58: zona neutral.
**NDAQ** (score 72, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (108.14) por encima de SMA50 (101.97).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 9.5%.
  - RSI 61: zona neutral.
**ARES** (score 71, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (133.70) por encima de SMA50 (126.00).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 7.8%.
  - RSI 54: zona neutral.
**CLX** (score 71, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (108.68) por encima de SMA50 (94.95).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 8.4%.
  - RSI 57: zona neutral.
**GEN** (score 71, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (30.37) por encima de SMA50 (26.97).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 8.3%.
  - RSI 57: zona neutral.
**NXPI** (score 71, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (258.24) por encima de SMA50 (248.16).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 10.7%.
  - RSI 52: zona neutral.
**CRL** (score 67, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (341.55) por encima de SMA50 (329.14).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 10.2%.
  - RSI 55: zona neutral.
**MAR** (score 63, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (421.37) por encima de SMA50 (398.67).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 4.3%.
  - RSI 49: zona neutral.
**ALL** (score 54, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (265.50) por encima de SMA50 (251.59).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 1.0%.
  - RSI 49: zona neutral.
**J** (score 50, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (153.60) por encima de SMA50 (147.81).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 1.1%.
  - RSI 42: zona neutral.
**TMO** (score 36, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (695.87) por encima de SMA50 (686.13).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 6.2%.
  - RSI 57: zona neutral.
**ISRG** (score 8, señal HOLD)
  - Tendencia de corto plazo bajista: SMA20 (428.59) por debajo de SMA50 (429.74).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: 4.8%.
  - RSI 41: zona neutral.
**CRM** (score -37, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (197.16) por debajo de SMA50 (219.12).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -0.4%.
  - RSI 26: sobreventa, posible rebote.
**OXY** (score -38, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (55.39) por debajo de SMA50 (58.31).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: 1.2%.
  - RSI 36: zona neutral.
**SNPS** (score -38, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (431.66) por debajo de SMA50 (452.84).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: 0.5%.
  - RSI 37: zona neutral.
**FANG** (score -39, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (179.79) por debajo de SMA50 (187.76).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: 2.7%.
  - RSI 55: zona neutral.
**FIS** (score -40, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (27.42) por debajo de SMA50 (31.95).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: 0.6%.
  - RSI 35: zona neutral.
**DVA** (score -41, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (167.51) por debajo de SMA50 (176.65).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: 0.1%.
  - RSI 36: zona neutral.
**AMD** (score -43, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (478.08) por debajo de SMA50 (526.80).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: 0.4%.
  - RSI 39: zona neutral.
**ROST** (score -43, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (221.38) por debajo de SMA50 (227.51).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -7.4%.
  - RSI 31: zona neutral.
**BG** (score -45, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (93.61) por debajo de SMA50 (98.94).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -1.0%.
  - RSI 37: zona neutral.
**ADM** (score -46, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (68.00) por debajo de SMA50 (74.16).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -2.2%.
  - RSI 33: zona neutral.
**NOW** (score -46, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (93.14) por debajo de SMA50 (118.05).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -4.7%.
  - RSI 20: sobreventa, posible rebote.
**ADI** (score -51, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (368.71) por debajo de SMA50 (390.43).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -2.0%.
  - RSI 41: zona neutral.
**COIN** (score -52, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (112.47) por debajo de SMA50 (146.58).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -3.7%.
  - RSI 34: zona neutral.
**WSM** (score -60, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (225.39) por debajo de SMA50 (238.14).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -10.5%.
  - RSI 16: sobreventa, posible rebote.
**ORCL** (score -62, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (111.89) por debajo de SMA50 (124.33).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -7.8%.
  - RSI 30: zona neutral.

---
_Generado automáticamente el 2026-12-07T20:06:54.101Z. Fuente de datos: Yahoo Finance (público, retrasado). No constituye asesoría financiera._
## Análisis cualitativo de cierre (agente con búsqueda web)

Las búsquedas web no devolvieron cobertura fechada del 2026-12-07 (cierre de S&P 500/Nasdaq ni noticias puntuales de los tickers); los resultados eran de meses anteriores o sin fecha confiable. Por eso no se atribuye el movimiento del día a ninguna noticia concreta. Contexto propio del reporte: régimen BAJISTA (SPY bajo su SMA200), VIX elevado (23.92), cartera combinada -0.3% vs el cierre anterior.

### Core (largo plazo)
- **JNJ**: no se encontró noticia fechada de hoy. Contexto: el riesgo de litigios por talco sigue siendo el tema recurrente según la cobertura encontrada; coincide con el gatillo de venta de research-notes (payout ratio >100% haría insostenible el dividendo). No contradice ni refuerza el caso alcista con datos de hoy.
- **XOM / CVX**: sin noticia de hoy. Cobertura previa (nov. 2026) las describe retrocediendo desde máximos de 52 semanas tras resultados del Q3; consistente con P&L no realizado negativo de ambas en el core.

### Satellite (técnico)
Sin noticias relevantes verificables para los tickers destacados.

### Fuentes
- [Zacks — Chevron, Exxon retreat from 52-week highs](https://www.zacks.com/commentary/3021223/chevron-exxon-mobil-stocks-retreat-from-52-week-highs-buy-the-dip)
- [Marketchameleon — JNJ overview](https://marketchameleon.com/Overview/JNJ)

⚠️ Este análisis cualitativo es generado por un agente con búsqueda web, no está validado por backtest, y sigue siendo parte de una simulación 100% educativa — no es asesoría financiera real.
