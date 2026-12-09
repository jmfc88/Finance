# Simulacion en paralelo

Actualizado: 2026-12-09 12:42 · dia 108 de ejecucion
Proxima revision de ponderacion en 12 dias.

- Operaciones cerradas: **441**
- Operaciones abiertas: 66

## Como acabaron

| Estado | Ops | % del total | Media |
|---|---|---|---|
| top | 4 | 1% | +16.71 EUR |
| beneficio | 19 | 4% | +8.43 EUR |
| flojo | 199 | 45% | +1.36 EUR |
| plano | 24 | 5% | -1.72 EUR |
| perdida | 106 | 24% | -7.28 EUR |
| nefasta | 89 | 20% | -7.47 EUR |

## Por tramo del ranking

| Franja | Ops | Media neta | Con 5 EUR+ | Llegaron al suelo | Sesiones |
|---|---|---|---|---|---|---|
| 1-10 | 85 | -2.11% | 5/85 (6%) | 16/85 | 9 |
| 11-20 | 113 | -2.16% | 8/113 (7%) | 20/113 | 9 |
| 21-30 | 243 | -2.29% | 10/243 (4%) | 41/243 | 9 |

## Contra el indice

Lo unico que dice si la seleccion vale. Perder un 2% con el indice
cayendo un 4% es GANARLE al mercado; perderlo con el indice subiendo
un 3% es un desastre. El numero suelto no significa nada.

| Franja | Ops | Operacion | Indice | Diferencia | Ganan al indice |
|---|---|---|---|---|---|
| 1-10 | 40 | -1.60% | -0.37% | **-1.23%** | 13/40 (32%) |
| 11-20 | 63 | -0.98% | -0.51% | **-0.47%** | 33/63 (52%) |
| 21-30 | 151 | -0.86% | -0.29% | **-0.57%** | 74/151 (49%) |

**En conjunto:** -1.01% de media frente a -0.36% del indice, una diferencia de **-0.65%**. 120 de 254 operaciones (47%) batieron a su indice.

La seleccion NO esta aportando: habria salido mejor comprar el
indice. Aqui si toca revisar la ponderacion del scoring.


**Como leerlo:** si la fila `top` no supera claramente a `media` y
`cola`, el score NO esta ordenando bien y hay que revisar los pesos.

## Por motivo de salida

- **plazo maximo**: 72 operaciones, media -0.30%

## Comparacion de reglas de salida

Todas sobre las MISMAS operaciones y los mismos dias.

| Regla | Media | Ops | Total | Aciertos | Peor |
|---|---|---|---|---|---|
| escalera + stop vol x4 | -0.77% | 230 | -177.93 EUR | 17/230 | -10.91 EUR |
| trailing pegado (3%) | -1.17% | 172 | -201.14 EUR | 20/172 | -10.00 EUR |
| escalera + stop vol x2.5 | -1.61% | 261 | -420.10 EUR | 14/261 | -10.63 EUR |
| escalera + stop vol x3 | -1.70% | 256 | -435.79 EUR | 14/256 | -12.76 EUR |
| LA REAL (escalera 25/08) | -2.22% | 441 | -979.06 EUR | 23/441 | -8.08 EUR |
| actual (8% / +5% / 5%) | -2.58% | 131 | -338.35 EUR | 15/131 | -10.00 EUR |
| arranca antes (+3%) | -2.65% | 141 | -373.30 EUR | 15/141 | -10.00 EUR |
| arranca despues (+8%) | -2.71% | 121 | -328.27 EUR | 15/121 | -10.00 EUR |
| trailing suelto (7%) | -3.14% | 119 | -373.43 EUR | 14/119 | -10.00 EUR |
| sin trailing, solo stop | -3.44% | 112 | -385.63 EUR | 12/112 | -10.00 EUR |
| stop corto (5%) | -4.63% | 269 | -1244.65 EUR | 14/269 | -7.00 EUR |

**Como leerlo:** se ordena por MEDIA por operacion, que es lo unico
comparable: cada regla cierra un numero distinto de operaciones, asi
que la que mas aguanta acumula menos total aunque sea mejor. La
columna `Ops` dice sobre cuantas se calcula cada fila. Mira tambien
`Peor`: una regla que gana mas pero con caidas grandes puede no
compensar.

## Conjunto

- Media neta: **-2.22%**
- Aciertos (>= 5 EUR limpios): 23/441 (5%)
- Resultado acumulado ficticio: -979.06 EUR sobre 441 x 100 EUR

## Analisis por factor

Cada factor se parte en tres grupos segun su valor y se compara como
acabaron. Si el grupo ALTO no va mejor que el BAJO, ese factor no
predice; si va peor, esta restando.

| Factor | Grupo | Ops | Media | Buenas | Malas |
|---|---|---|---|---|---|---|
| nota global | bajo | 147 | -1.52 EUR | 4% | 33% |
| nota global | medio | 147 | -2.72 EUR | 5% | 48% |
| nota global | alto | 147 | -2.43 EUR | 7% | 52% |
| puesto en el ranking | bajo | 147 | -2.07 EUR | 7% | 48% |
| puesto en el ranking | medio | 147 | -2.48 EUR | 5% | 46% |
| puesto en el ranking | alto | 147 | -2.11 EUR | 4% | 39% |
| potencial hasta objetivo | bajo | 147 | -2.47 EUR | 5% | 44% |
| potencial hasta objetivo | medio | 147 | -2.55 EUR | 3% | 46% |
| potencial hasta objetivo | alto | 147 | -1.65 EUR | 7% | 42% |
| dispersion | bajo | 147 | -2.09 EUR | 6% | 46% |
| dispersion | medio | 147 | -2.69 EUR | 4% | 46% |
| dispersion | alto | 147 | -1.88 EUR | 5% | 40% |
| % compra fuerte | bajo | 138 | -2.34 EUR | 4% | 43% |
| % compra fuerte | medio | 138 | -1.93 EUR | 7% | 44% |
| % compra fuerte | alto | 140 | -2.38 EUR | 4% | 44% |
| momentum 30d | bajo | 147 | -2.05 EUR | 6% | 44% |
| momentum 30d | medio | 147 | -2.25 EUR | 7% | 46% |
| momentum 30d | alto | 147 | -2.35 EUR | 2% | 43% |
| fuerza relativa | bajo | 147 | -2.59 EUR | 6% | 51% |
| fuerza relativa | medio | 147 | -1.96 EUR | 7% | 42% |
| fuerza relativa | alto | 147 | -2.11 EUR | 3% | 39% |
| RSI | bajo | 147 | -2.16 EUR | 6% | 46% |
| RSI | medio | 147 | -2.44 EUR | 7% | 48% |
| RSI | alto | 147 | -2.06 EUR | 3% | 39% |
| volumen relativo | bajo | 141 | -1.73 EUR | 9% | 43% |
| volumen relativo | medio | 141 | -2.15 EUR | 3% | 40% |
| volumen relativo | alto | 142 | -2.68 EUR | 4% | 45% |
| volatilidad | bajo | 141 | -1.59 EUR | 6% | 36% |
| volatilidad | medio | 141 | -2.04 EUR | 6% | 42% |
| volatilidad | alto | 142 | -2.92 EUR | 3% | 51% |
| liquidez | bajo | 141 | -2.35 EUR | 6% | 46% |
| liquidez | medio | 141 | -2.03 EUR | 4% | 41% |
| liquidez | alto | 142 | -2.18 EUR | 6% | 42% |
| distancia max 52s | bajo | 141 | -1.77 EUR | 6% | 40% |
| distancia max 52s | medio | 141 | -1.98 EUR | 5% | 42% |
| distancia max 52s | alto | 142 | -2.81 EUR | 4% | 46% |
| consenso | buy | 316 | -2.21 EUR | 5% | 43% |
| consenso | strong_buy | 125 | -2.24 EUR | 6% | 48% |
| tendencia tecnica | alcista | 220 | -2.51 EUR | 5% | 45% |
| tendencia tecnica | mixta | 125 | -2.47 EUR | 4% | 47% |
| tendencia tecnica | bajista | 96 | -1.23 EUR | 8% | 38% |
| tendencia analistas | mejorando | 198 | -2.21 EUR | 5% | 44% |
| tendencia analistas | estable | 151 | -2.58 EUR | 6% | 48% |
| tendencia analistas | empeorando | 18 | -2.35 EUR | 6% | 50% |
| regimen de mercado | neutro | 186 | -2.01 EUR | 8% | 44% |
| regimen de mercado | adverso | 140 | -1.57 EUR | 3% | 32% |
| regimen de mercado | favorable | 115 | -3.36 EUR | 3% | 59% |
| catalizador | con catalizador | 17 | -1.74 EUR | 6% | 35% |
| catalizador | sin catalizador | 424 | -2.24 EUR | 5% | 45% |

### Que factor separa mas

Diferencia entre el grupo alto y el bajo. Positivo = mas valor
es mejor. Negativo = el factor esta al reves y penaliza acertar.

| Factor | Bajo | Alto | Diferencia |
|---|---|---|---|
| potencial hasta objetivo | -2.47 | -1.65 | **+0.82 EUR** |
| fuerza relativa | -2.59 | -2.11 | **+0.48 EUR** |
| dispersion | -2.09 | -1.88 | **+0.21 EUR** |
| liquidez | -2.35 | -2.18 | **+0.17 EUR** |
| RSI | -2.16 | -2.06 | **+0.09 EUR** |
| puesto en el ranking | -2.07 | -2.11 | **-0.04 EUR** |
| % compra fuerte | -2.34 | -2.38 | **-0.04 EUR** |
| momentum 30d | -2.05 | -2.35 | **-0.30 EUR** |
| nota global | -1.52 | -2.43 | **-0.91 EUR** |
| volumen relativo | -1.73 | -2.68 | **-0.95 EUR** |
| distancia max 52s | -1.77 | -2.81 | **-1.04 EUR** |
| volatilidad | -1.59 | -2.92 | **-1.33 EUR** |

Los de arriba merecen MAS peso; los de abajo, menos o al reves.
