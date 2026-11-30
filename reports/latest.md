# Reporte diario de inversión (simulado) — 2026-11-30

> ⚠️ **Simulación educativa con dinero ficticio.** No es asesoría financiera real ni una recomendación de inversión. No constituye asesoría financiera.

## Resumen combinado (core + satellite)

- Capital inicial total: $1000.00
- Valor total hoy: **$986.53**
- P&L acumulado: $-13.47 (-1.35%)
- Core (70%, largo plazo): $709.00 (+1.29%) | Satellite (30%, técnico): $277.53 (-7.49%)

**Régimen de mercado: ALCISTA** (benchmark vs su SMA200) — _solo informativo, no bloquea trades del satellite: lo probamos como filtro y empeoró el resultado fuera de muestra (ver validación multi-régimen)._

## Panorama de riesgo macro (contexto, no predicción)

- **VIX**: 22.06 — ELEVADO (Por encima del promedio histórico (~15-20).) Variación 10d: -3.4 pts.
- **Curva de rendimientos (10 años vs 3 meses)**: +0.78 pts — normal (sin inversión).
- **Spread de crédito (proxy HYG vs LQD, 20d)**: -0.71 pts — normal.
- **Índice dólar (DXY)**: 104.40 (variación 10d: +0.85)

## 🏛️ Core — largo plazo, dividendos (70% del capital)

Comprado una sola vez, en partes iguales, en empresas de calidad con dividendo real. No se tradea con señales técnicas diarias — la lógica acá es "ser dueño y aguantar", no "adivinar el próximo movimiento".

| Ticker | Sector | Shares | Costo prom. | Precio actual | Valor total | % del sleeve | P&L no realizado | Último dividendo (de la empresa) | Cobrado este año | Cobrado desde el inicio |
|---|---|---|---|---|---|---|---|---|---|---|
| JNJ | Health Care | 0.270 | $259.61 | $273.76 | $73.81 | 10.4% | $3.81 (+5.45%) | $1.3400/acción (2026-11-24) | $0.00 | $0.00 |
| PG | Consumer Staples | 0.442 | $158.20 | $173.07 | $76.58 | 10.8% | $6.58 (+9.40%) | $1.0890/acción (2026-10-23) | $0.00 | $0.00 |
| KO | Consumer Staples | 0.755 | $92.72 | $96.40 | $72.77 | 10.3% | $2.77 (+3.96%) | $0.5300/acción (2026-09-15) | $0.00 | $0.00 |
| XOM | Energy | 0.395 | $177.30 | $162.48 | $64.15 | 9.0% | $-5.85 (-8.36%) | $1.0700/acción (2026-11-16) | $0.00 | $0.00 |
| CVX | Energy | 0.311 | $224.78 | $213.18 | $66.39 | 9.4% | $-3.61 (-5.16%) | $1.7800/acción (2026-11-18) | $0.00 | $0.00 |
| JPM | Financials | 0.209 | $335.73 | $324.74 | $67.71 | 9.5% | $-2.29 (-3.27%) | $1.6500/acción (2026-10-06) | $0.00 | $0.00 |
| MSFT | Information Technology | 0.131 | $532.73 | $488.21 | $64.15 | 9.0% | $-5.85 (-8.36%) | $0.9800/acción (2026-11-19) | $0.00 | $0.00 |
| V | Financials | 0.172 | $406.96 | $430.08 | $73.98 | 10.4% | $3.98 (+5.68%) | $0.7800/acción (2026-11-10) | $0.00 | $0.00 |
| LMT | Industrials | 0.127 | $549.38 | $609.79 | $77.70 | 11.0% | $7.70 (+11.00%) | $3.4500/acción (2026-09-01) | $0.00 | $0.00 |
| TXN | Information Technology | 0.249 | $279.65 | $288.15 | $71.77 | 10.1% | $2.12 (+3.04%) | $1.5200/acción (2026-10-30) | $0.00 | $0.00 |

**Dividendos acumulados desde el inicio: $0.00**

## 🛰️ Satellite — técnico, corto/mediano plazo (30% del capital)

El motor multi-factor sobre el S&P 500 completo (SMA, momentum, RSI). ⚠️ Esta porción **no tiene edge validado fuera de muestra** — ver `GRADUATION_CRITERIA.md`. Es la parte de aprendizaje/experimentación, con riesgo acotado al 30% del capital.

| Ticker | Sector | Shares | Costo prom. | Precio actual | Valor total | % del sleeve | P&L no realizado |
|---|---|---|---|---|---|---|---|
| ISRG | Health Care | 0.221 | $438.48 | $429.72 | $95.10 | 34.3% | $-1.94 (-2.00%) |
| TMO | Health Care | 0.114 | $690.08 | $687.53 | $78.69 | 28.4% | $-0.29 (-0.37%) |
| CRL | Health Care | 0.062 | $339.66 | $346.35 | $21.52 | 7.8% | $0.42 (+1.97%) |
| MAR | Consumer Discretionary | 0.027 | $396.80 | $421.35 | $11.22 | 4.0% | $0.65 (+6.19%) |
| J | Industrials | 0.327 | $154.68 | $145.27 | $47.47 | 17.1% | $-3.07 (-6.08%) |
| ALL | Financials | 0.038 | $268.70 | $266.57 | $10.06 | 3.6% | $-0.08 (-0.79%) |

### Concentración y correlación (informativo)

- Posiciones: 6 · N efectivo por peso (1/HHI): **3.84**
- Correlación promedio entre posiciones (retornos diarios, últimas 60 ruedas): **0.19** → N efectivo ajustado por correlación: **2.47**
- Por sector: Health Care 74% · Industrials 18% · Consumer Discretionary 4% · Financials 4%

_Solo mide el riesgo; no cambia decisiones. Un tope sectorial y otras formas de diversificar ya se probaron y empeoraron el resultado fuera de muestra (ver `GRADUATION_CRITERIA.md`)._

### Movimientos ejecutados hoy

_No se ejecutaron movimientos hoy._

### Señales destacadas (top 15 + posiciones abiertas, de 503 tickers evaluados)

| Ticker | Sector | Score | Señal | Precio | Motivo principal |
|---|---|---|---|---|---|
| MRNA | Health Care | 81 | BUY | $242.32 | Tendencia de corto plazo alcista: SMA20 (228.55) por encima de SMA50 (215.55). |
| TSCO | Consumer Discretionary | 67 | BUY | $38.94 | Tendencia de corto plazo alcista: SMA20 (37.51) por encima de SMA50 (34.47). |
| SYK | Health Care | 66 | BUY | $326.43 | Tendencia de corto plazo alcista: SMA20 (320.61) por encima de SMA50 (300.12). |
| ZBH | Health Care | 66 | BUY | $108.82 | Tendencia de corto plazo alcista: SMA20 (105.08) por encima de SMA50 (97.72). |
| PHM | Consumer Discretionary | 64 | BUY | $130.91 | Tendencia de corto plazo alcista: SMA20 (129.61) por encima de SMA50 (121.87). |
| DLTR | Consumer Staples | 63 | BUY | $146.94 | Tendencia de corto plazo alcista: SMA20 (141.48) por encima de SMA50 (128.53). |
| TSN | Consumer Staples | 63 | BUY | $62.70 | Tendencia de corto plazo alcista: SMA20 (61.43) por encima de SMA50 (56.64). |
| VMC | Materials | 63 | BUY | $292.78 | Tendencia de corto plazo alcista: SMA20 (283.98) por encima de SMA50 (264.92). |
| DIS | Communication Services | 62 | BUY | $127.99 | Tendencia de corto plazo alcista: SMA20 (119.76) por encima de SMA50 (112.46). |
| DHI | Consumer Discretionary | 61 | BUY | $152.57 | Tendencia de corto plazo alcista: SMA20 (149.50) por encima de SMA50 (143.27). |
| LUV | Industrials | 61 | BUY | $46.67 | Tendencia de corto plazo alcista: SMA20 (45.59) por encima de SMA50 (43.19). |
| CMG | Consumer Discretionary | 60 | BUY | $37.10 | Tendencia de corto plazo alcista: SMA20 (35.78) por encima de SMA50 (32.76). |
| DRI | Consumer Discretionary | 60 | BUY | $243.57 | Tendencia de corto plazo alcista: SMA20 (231.57) por encima de SMA50 (216.95). |
| MCD | Consumer Discretionary | 60 | BUY | $278.83 | Tendencia de corto plazo alcista: SMA20 (275.98) por encima de SMA50 (255.17). |
| ARES | Financials | 59 | BUY | $138.36 | Tendencia de corto plazo alcista: SMA20 (132.79) por encima de SMA50 (124.61). |
| CRL | Health Care | 54 | BUY | $346.35 | Tendencia de corto plazo alcista: SMA20 (336.06) por encima de SMA50 (322.17). |
| MAR | Consumer Discretionary | 47 | BUY | $421.35 | Tendencia de corto plazo alcista: SMA20 (419.47) por encima de SMA50 (391.01). |
| ALL | Financials | 38 | BUY | $266.57 | Tendencia de corto plazo alcista: SMA20 (265.74) por encima de SMA50 (249.00). |
| J | Industrials | 35 | BUY | $145.27 | Tendencia de corto plazo alcista: SMA20 (154.59) por encima de SMA50 (146.92). |
| ISRG | Health Care | 27 | HOLD | $429.72 | Tendencia de corto plazo alcista: SMA20 (437.90) por encima de SMA50 (427.98). |
| TMO | Health Care | 27 | HOLD | $687.53 | Tendencia de corto plazo alcista: SMA20 (694.25) por encima de SMA50 (683.03). |
| NOW | Information Technology | -69 | SELL | $90.77 | Tendencia de corto plazo bajista: SMA20 (97.74) por debajo de SMA50 (123.10). |
| BG | Consumer Staples | -70 | SELL | $89.65 | Tendencia de corto plazo bajista: SMA20 (94.69) por debajo de SMA50 (100.76). |
| TPL | Energy | -70 | SELL | $269.54 | Tendencia de corto plazo bajista: SMA20 (280.83) por debajo de SMA50 (318.65). |
| VRT | Industrials | -70 | SELL | $186.11 | Tendencia de corto plazo bajista: SMA20 (192.98) por debajo de SMA50 (216.83). |
| DVN | Energy | -71 | SELL | $43.92 | Tendencia de corto plazo bajista: SMA20 (43.69) por debajo de SMA50 (46.92). |
| LITE | Information Technology | -71 | SELL | $549.30 | Tendencia de corto plazo bajista: SMA20 (565.77) por debajo de SMA50 (789.14). |
| CRM | Information Technology | -71 | SELL | $196.01 | Tendencia de corto plazo bajista: SMA20 (206.36) por debajo de SMA50 (224.16). |
| SMCI | Information Technology | -72 | SELL | $23.75 | Tendencia de corto plazo bajista: SMA20 (26.25) por debajo de SMA50 (33.58). |
| BE | Industrials | -73 | SELL | $175.35 | Tendencia de corto plazo bajista: SMA20 (179.11) por debajo de SMA50 (223.68). |
| AMD | Information Technology | -74 | SELL | $430.48 | Tendencia de corto plazo bajista: SMA20 (478.41) por debajo de SMA50 (543.35). |
| TWLO | Information Technology | -74 | SELL | $187.84 | Tendencia de corto plazo bajista: SMA20 (198.06) por debajo de SMA50 (242.68). |
| AMAT | Information Technology | -75 | SELL | $332.35 | Tendencia de corto plazo bajista: SMA20 (349.49) por debajo de SMA50 (415.35). |
| LRCX | Information Technology | -75 | SELL | $197.36 | Tendencia de corto plazo bajista: SMA20 (210.29) por debajo de SMA50 (259.45). |
| ORCL | Information Technology | -76 | SELL | $110.74 | Tendencia de corto plazo bajista: SMA20 (116.18) por debajo de SMA50 (128.36). |
| MU | Information Technology | -78 | SELL | $696.91 | Tendencia de corto plazo bajista: SMA20 (719.04) por debajo de SMA50 (882.43). |

#### Detalle de razonamiento (señales destacadas)

**MRNA** (score 81, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (228.55) por encima de SMA50 (215.55).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 8.5%.
  - RSI 40: zona neutral.
**TSCO** (score 67, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (37.51) por encima de SMA50 (34.47).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 7.5%.
  - RSI 60: zona neutral.
**SYK** (score 66, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (320.61) por encima de SMA50 (300.12).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 5.4%.
  - RSI 51: zona neutral.
**ZBH** (score 66, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (105.08) por encima de SMA50 (97.72).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 5.4%.
  - RSI 51: zona neutral.
**PHM** (score 64, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (129.61) por encima de SMA50 (121.87).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 3.1%.
  - RSI 42: zona neutral.
**DLTR** (score 63, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (141.48) por encima de SMA50 (128.53).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 6.4%.
  - RSI 61: zona neutral.
**TSN** (score 63, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (61.43) por encima de SMA50 (56.64).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 6.6%.
  - RSI 61: zona neutral.
**VMC** (score 63, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (283.98) por encima de SMA50 (264.92).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 5.1%.
  - RSI 53: zona neutral.
**DIS** (score 62, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (119.76) por encima de SMA50 (112.46).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 7.6%.
  - RSI 68: zona neutral.
**DHI** (score 61, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (149.50) por encima de SMA50 (143.27).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 4.8%.
  - RSI 46: zona neutral.
**LUV** (score 61, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (45.59) por encima de SMA50 (43.19).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 3.8%.
  - RSI 52: zona neutral.
**CMG** (score 60, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (35.78) por encima de SMA50 (32.76).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 5.1%.
  - RSI 59: zona neutral.
**DRI** (score 60, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (231.57) por encima de SMA50 (216.95).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 6.5%.
  - RSI 65: zona neutral.
**MCD** (score 60, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (275.98) por encima de SMA50 (255.17).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 2.5%.
  - RSI 46: zona neutral.
**ARES** (score 59, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (132.79) por encima de SMA50 (124.61).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 2.8%.
  - RSI 48: zona neutral.
**CRL** (score 54, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (336.06) por encima de SMA50 (322.17).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: 2.5%.
  - RSI 46: zona neutral.
**MAR** (score 47, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (419.47) por encima de SMA50 (391.01).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -0.3%.
  - RSI 54: zona neutral.
**ALL** (score 38, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (265.74) por encima de SMA50 (249.00).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -0.4%.
  - RSI 68: zona neutral.
**J** (score 35, señal BUY)
  - Tendencia de corto plazo alcista: SMA20 (154.59) por encima de SMA50 (146.92).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -8.2%.
  - RSI 34: zona neutral.
**ISRG** (score 27, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (437.90) por encima de SMA50 (427.98).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -3.1%.
  - RSI 37: zona neutral.
**TMO** (score 27, señal HOLD)
  - Tendencia de corto plazo alcista: SMA20 (694.25) por encima de SMA50 (683.03).
  - Precio por encima de la media de 200 días: contexto de fondo alcista.
  - Momentum 10d: -1.8%.
  - RSI 34: zona neutral.
**NOW** (score -69, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (97.74) por debajo de SMA50 (123.10).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -11.2%.
  - RSI 31: zona neutral.
**BG** (score -70, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (94.69) por debajo de SMA50 (100.76).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -11.2%.
  - RSI 33: zona neutral.
**TPL** (score -70, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (280.83) por debajo de SMA50 (318.65).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -7.7%.
  - RSI 45: zona neutral.
**VRT** (score -70, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (192.98) por debajo de SMA50 (216.83).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -7.8%.
  - RSI 44: zona neutral.
**DVN** (score -71, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (43.69) por debajo de SMA50 (46.92).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -5.7%.
  - RSI 56: zona neutral.
**LITE** (score -71, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (565.77) por debajo de SMA50 (789.14).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -7.9%.
  - RSI 45: zona neutral.
**CRM** (score -71, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (206.36) por debajo de SMA50 (224.16).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -10.0%.
  - RSI 35: zona neutral.
**SMCI** (score -72, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (26.25) por debajo de SMA50 (33.58).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -11.6%.
  - RSI 37: zona neutral.
**BE** (score -73, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (179.11) por debajo de SMA50 (223.68).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -8.7%.
  - RSI 44: zona neutral.
**AMD** (score -74, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (478.41) por debajo de SMA50 (543.35).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -19.4%.
  - RSI 40: zona neutral.
**TWLO** (score -74, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (198.06) por debajo de SMA50 (242.68).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -11.1%.
  - RSI 39: zona neutral.
**AMAT** (score -75, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (349.49) por debajo de SMA50 (415.35).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -10.2%.
  - RSI 42: zona neutral.
**LRCX** (score -75, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (210.29) por debajo de SMA50 (259.45).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -12.6%.
  - RSI 41: zona neutral.
**ORCL** (score -76, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (116.18) por debajo de SMA50 (128.36).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -11.7%.
  - RSI 43: zona neutral.
**MU** (score -78, señal SELL)
  - Tendencia de corto plazo bajista: SMA20 (719.04) por debajo de SMA50 (882.43).
  - Precio por debajo de la media de 200 días: contexto de fondo bajista.
  - Momentum 10d: -10.5%.
  - RSI 47: zona neutral.

---
_Generado automáticamente el 2026-11-30T20:07:19.884Z. Fuente de datos: Yahoo Finance (público, retrasado). No constituye asesoría financiera._
## Análisis cualitativo de cierre (agente con búsqueda web)

No se pudo confirmar el cierre de los índices de EEUU del 2026-11-30: las búsquedas devolvieron solo notas de fechas anteriores (p. ej. S&P 500 en 7,323.63 el 2026-11-18, con la jornada del 11/30 aún no indexada). Por eso no se atribuye una causa al movimiento del día. Contexto propio del bot: VIX 22.06 (elevado), régimen ALCISTA, 0 trades del satellite.

### Core (largo plazo)
- **MSFT**: no se encontró noticia fechada de hoy. Lo más reciente: Phillip Securities bajó a Neutral (2026-10-12) y reportes sin confirmar de buyouts a 60,000 empleados. Consenso general sigue "Strong Buy", coherente con el veredicto POSITIVO de research-notes (aunque la posición está -8.4%).
- **JNJ**: sin noticia web de hoy, pero research-notes registra un gatillo de venta (payout ratio >100% haría insostenible el dividendo). Esto disparó la alerta por email.

Para el resto de tickers del core y del satellite no se encontró noticia relevante verificable.

### Satellite (técnico)
Sin noticias relevantes encontradas para las posiciones abiertas.

### Fuentes
- [Stock market today: S&P 500, Dow rise to end a rocky month](https://finance.yahoo.com/news/live/stock-market-today-sp-500-dow-rise-to-end-a-rocky-month-nasdaq-snaps-7-month-win-streak-180355656.html)
- [How major US stock indexes fared Wednesday 11/18/2026](https://www.lanacion.com.ar/usa/how-major-us-stock-indexes-fared-wednesday-11182026-nid18112026/)
- [MSFT en StreetInsider](https://www.streetinsider.com/dr/quote.php?q=MSFT)
- [MSFT en 247wallst](https://247wallst.com/companies/MSFT/?tpid=1691230)

⚠️ Este análisis cualitativo es generado por un agente con búsqueda web, no está validado por backtest, y sigue siendo parte de una simulación 100% educativa — no es asesoría financiera real.
