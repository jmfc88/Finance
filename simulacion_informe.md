# Simulacion en paralelo

Actualizado: 2026-12-15 06:39 · dia 114 de ejecucion
Proxima revision de ponderacion en 6 dias.

- Operaciones cerradas: **471**
- Operaciones abiertas: 58

## Como acabaron

| Estado | Ops | % del total | Media |
|---|---|---|---|
| top | 6 | 1% | +17.71 EUR |
| beneficio | 24 | 5% | +8.67 EUR |
| flojo | 213 | 45% | +1.35 EUR |
| plano | 24 | 5% | -1.72 EUR |
| perdida | 113 | 24% | -7.29 EUR |
| nefasta | 91 | 19% | -7.48 EUR |

## Por tramo del ranking

| Franja | Ops | Media neta | Con 5 EUR+ | Llegaron al suelo | Sesiones |
|---|---|---|---|---|---|---|
| 1-10 | 89 | -2.04% | 5/89 (6%) | 17/89 | 9 |
| 11-20 | 119 | -2.14% | 9/119 (8%) | 22/119 | 9 |
| 21-30 | 263 | -1.93% | 16/263 (6%) | 51/263 | 9 |

## Contra el indice

Lo unico que dice si la seleccion vale. Perder un 2% con el indice
cayendo un 4% es GANARLE al mercado; perderlo con el indice subiendo
un 3% es un desastre. El numero suelto no significa nada.

| Franja | Ops | Operacion | Indice | Diferencia | Ganan al indice |
|---|---|---|---|---|---|
| 1-10 | 44 | -1.52% | -0.35% | **-1.16%** | 16/44 (36%) |
| 11-20 | 69 | -1.05% | -0.64% | **-0.41%** | 36/69 (52%) |
| 21-30 | 171 | -0.47% | -0.61% | **+0.13%** | 89/171 (52%) |

**En conjunto:** -0.77% de media frente a -0.57% del indice, una diferencia de **-0.20%**. 141 de 284 operaciones (50%) batieron a su indice.

La seleccion NO esta aportando: habria salido mejor comprar el
indice. Aqui si toca revisar la ponderacion del scoring.


**Como leerlo:** si la fila `top` no supera claramente a `media` y
`cola`, el score NO esta ordenando bien y hay que revisar los pesos.

## Por motivo de salida

- **plazo maximo**: 76 operaciones, media +0.30%

## Comparacion de reglas de salida

Todas sobre las MISMAS operaciones y los mismos dias.

| Regla | Media | Ops | Total | Aciertos | Peor |
|---|---|---|---|---|---|
| escalera + stop vol x4 | -0.51% | 257 | -131.46 EUR | 23/257 | -10.91 EUR |
| trailing pegado (3%) | -0.62% | 187 | -115.19 EUR | 27/187 | -10.00 EUR |
| escalera + stop vol x2.5 | -1.43% | 291 | -416.69 EUR | 18/291 | -10.63 EUR |
| escalera + stop vol x3 | -1.55% | 286 | -442.99 EUR | 18/286 | -12.76 EUR |
| actual (8% / +5% / 5%) | -1.96% | 140 | -274.89 EUR | 20/140 | -10.00 EUR |
| LA REAL (escalera 25/08) | -2.00% | 471 | -943.57 EUR | 30/471 | -8.08 EUR |
| arranca despues (+8%) | -2.05% | 128 | -262.97 EUR | 20/128 | -10.00 EUR |
| arranca antes (+3%) | -2.08% | 151 | -313.65 EUR | 20/151 | -10.00 EUR |
| trailing suelto (7%) | -2.61% | 124 | -323.56 EUR | 18/124 | -10.00 EUR |
| sin trailing, solo stop | -2.94% | 116 | -340.93 EUR | 15/116 | -10.00 EUR |
| stop corto (5%) | -4.47% | 287 | -1283.99 EUR | 17/287 | -7.00 EUR |

**Como leerlo:** se ordena por MEDIA por operacion, que es lo unico
comparable: cada regla cierra un numero distinto de operaciones, asi
que la que mas aguanta acumula menos total aunque sea mejor. La
columna `Ops` dice sobre cuantas se calcula cada fila. Mira tambien
`Peor`: una regla que gana mas pero con caidas grandes puede no
compensar.

## Conjunto

- Media neta: **-2.00%**
- Aciertos (>= 5 EUR limpios): 30/471 (6%)
- Resultado acumulado ficticio: -943.57 EUR sobre 471 x 100 EUR

## Analisis por factor

Cada factor se parte en tres grupos segun su valor y se compara como
acabaron. Si el grupo ALTO no va mejor que el BAJO, ese factor no
predice; si va peor, esta restando.

| Factor | Grupo | Ops | Media | Buenas | Malas |
|---|---|---|---|---|---|---|
| nota global | bajo | 157 | -1.24 EUR | 6% | 32% |
| nota global | medio | 157 | -2.41 EUR | 6% | 47% |
| nota global | alto | 157 | -2.37 EUR | 6% | 51% |
| puesto en el ranking | bajo | 157 | -2.21 EUR | 6% | 48% |
| puesto en el ranking | medio | 157 | -1.91 EUR | 7% | 43% |
| puesto en el ranking | alto | 157 | -1.89 EUR | 6% | 39% |
| potencial hasta objetivo | bajo | 157 | -2.35 EUR | 6% | 43% |
| potencial hasta objetivo | medio | 157 | -2.43 EUR | 4% | 47% |
| potencial hasta objetivo | alto | 157 | -1.23 EUR | 10% | 40% |
| dispersion | bajo | 157 | -2.16 EUR | 6% | 47% |
| dispersion | medio | 157 | -2.06 EUR | 7% | 44% |
| dispersion | alto | 157 | -1.79 EUR | 6% | 39% |
| % compra fuerte | bajo | 148 | -1.86 EUR | 5% | 41% |
| % compra fuerte | medio | 148 | -1.98 EUR | 8% | 45% |
| % compra fuerte | alto | 149 | -2.16 EUR | 5% | 42% |
| momentum 30d | bajo | 157 | -1.97 EUR | 6% | 43% |
| momentum 30d | medio | 157 | -1.95 EUR | 10% | 45% |
| momentum 30d | alto | 157 | -2.09 EUR | 3% | 42% |
| fuerza relativa | bajo | 157 | -2.41 EUR | 6% | 50% |
| fuerza relativa | medio | 157 | -1.85 EUR | 9% | 43% |
| fuerza relativa | alto | 157 | -1.75 EUR | 4% | 38% |
| RSI | bajo | 157 | -1.87 EUR | 8% | 45% |
| RSI | medio | 157 | -2.15 EUR | 8% | 46% |
| RSI | alto | 157 | -1.99 EUR | 3% | 38% |
| volumen relativo | bajo | 151 | -1.64 EUR | 10% | 43% |
| volumen relativo | medio | 151 | -2.17 EUR | 3% | 41% |
| volumen relativo | alto | 152 | -2.08 EUR | 6% | 42% |
| volatilidad | bajo | 151 | -1.36 EUR | 7% | 34% |
| volatilidad | medio | 151 | -2.35 EUR | 6% | 45% |
| volatilidad | alto | 152 | -2.18 EUR | 6% | 47% |
| liquidez | bajo | 151 | -2.32 EUR | 6% | 46% |
| liquidez | medio | 151 | -1.37 EUR | 7% | 38% |
| liquidez | alto | 152 | -2.20 EUR | 6% | 43% |
| distancia max 52s | bajo | 151 | -1.18 EUR | 9% | 38% |
| distancia max 52s | medio | 151 | -2.06 EUR | 5% | 43% |
| distancia max 52s | alto | 152 | -2.64 EUR | 5% | 45% |
| consenso | buy | 335 | -2.16 EUR | 6% | 43% |
| consenso | strong_buy | 136 | -1.62 EUR | 7% | 45% |
| tendencia tecnica | alcista | 236 | -2.29 EUR | 6% | 44% |
| tendencia tecnica | mixta | 133 | -2.25 EUR | 5% | 47% |
| tendencia tecnica | bajista | 102 | -1.03 EUR | 10% | 37% |
| tendencia analistas | mejorando | 208 | -1.96 EUR | 7% | 43% |
| tendencia analistas | estable | 161 | -2.49 EUR | 7% | 48% |
| tendencia analistas | empeorando | 18 | -2.35 EUR | 6% | 50% |
| regimen de mercado | neutro | 192 | -1.96 EUR | 8% | 43% |
| regimen de mercado | adverso | 164 | -1.10 EUR | 7% | 32% |
| regimen de mercado | favorable | 115 | -3.36 EUR | 3% | 59% |
| catalizador | con catalizador | 17 | -1.74 EUR | 6% | 35% |
| catalizador | sin catalizador | 454 | -2.01 EUR | 6% | 44% |

### Que factor separa mas

Diferencia entre el grupo alto y el bajo. Positivo = mas valor
es mejor. Negativo = el factor esta al reves y penaliza acertar.

| Factor | Bajo | Alto | Diferencia |
|---|---|---|---|
| potencial hasta objetivo | -2.35 | -1.23 | **+1.12 EUR** |
| fuerza relativa | -2.41 | -1.75 | **+0.66 EUR** |
| dispersion | -2.16 | -1.79 | **+0.37 EUR** |
| puesto en el ranking | -2.21 | -1.89 | **+0.32 EUR** |
| liquidez | -2.32 | -2.20 | **+0.12 EUR** |
| momentum 30d | -1.97 | -2.09 | **-0.12 EUR** |
| RSI | -1.87 | -1.99 | **-0.12 EUR** |
| % compra fuerte | -1.86 | -2.16 | **-0.30 EUR** |
| volumen relativo | -1.64 | -2.08 | **-0.45 EUR** |
| volatilidad | -1.36 | -2.18 | **-0.82 EUR** |
| nota global | -1.24 | -2.37 | **-1.13 EUR** |
| distancia max 52s | -1.18 | -2.64 | **-1.46 EUR** |

Los de arriba merecen MAS peso; los de abajo, menos o al reves.
