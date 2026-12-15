# Simulacion en paralelo

Actualizado: 2026-12-15 15:26 · dia 114 de ejecucion
Proxima revision de ponderacion en 6 dias.

- Operaciones cerradas: **477**
- Operaciones abiertas: 55

## Como acabaron

| Estado | Ops | % del total | Media |
|---|---|---|---|
| top | 6 | 1% | +17.71 EUR |
| beneficio | 24 | 5% | +8.67 EUR |
| flojo | 215 | 45% | +1.35 EUR |
| plano | 25 | 5% | -1.72 EUR |
| perdida | 116 | 24% | -7.29 EUR |
| nefasta | 91 | 19% | -7.48 EUR |

## Por tramo del ranking

| Franja | Ops | Media neta | Con 5 EUR+ | Llegaron al suelo | Sesiones |
|---|---|---|---|---|---|---|
| 1-10 | 91 | -2.04% | 5/91 (5%) | 18/91 | 9 |
| 11-20 | 119 | -2.14% | 9/119 (8%) | 22/119 | 9 |
| 21-30 | 267 | -1.96% | 16/267 (6%) | 51/267 | 9 |

## Contra el indice

Lo unico que dice si la seleccion vale. Perder un 2% con el indice
cayendo un 4% es GANARLE al mercado; perderlo con el indice subiendo
un 3% es un desastre. El numero suelto no significa nada.

| Franja | Ops | Operacion | Indice | Diferencia | Ganan al indice |
|---|---|---|---|---|---|
| 1-10 | 46 | -1.54% | -0.43% | **-1.11%** | 17/46 (37%) |
| 11-20 | 69 | -1.05% | -0.64% | **-0.41%** | 36/69 (52%) |
| 21-30 | 175 | -0.56% | -0.66% | **+0.10%** | 91/175 (52%) |

**En conjunto:** -0.83% de media frente a -0.62% del indice, una diferencia de **-0.21%**. 144 de 290 operaciones (50%) batieron a su indice.

La seleccion NO esta aportando: habria salido mejor comprar el
indice. Aqui si toca revisar la ponderacion del scoring.


**Como leerlo:** si la fila `top` no supera claramente a `media` y
`cola`, el score NO esta ordenando bien y hay que revisar los pesos.

## Por motivo de salida

- **plazo maximo**: 78 operaciones, media +0.20%

## Comparacion de reglas de salida

Todas sobre las MISMAS operaciones y los mismos dias.

| Regla | Media | Ops | Total | Aciertos | Peor |
|---|---|---|---|---|---|
| escalera + stop vol x4 | -0.55% | 262 | -145.21 EUR | 23/262 | -10.91 EUR |
| trailing pegado (3%) | -0.65% | 189 | -122.14 EUR | 27/189 | -10.00 EUR |
| escalera + stop vol x2.5 | -1.46% | 297 | -433.96 EUR | 18/297 | -10.63 EUR |
| escalera + stop vol x3 | -1.58% | 292 | -460.32 EUR | 18/292 | -12.76 EUR |
| actual (8% / +5% / 5%) | -1.98% | 142 | -281.84 EUR | 20/142 | -10.00 EUR |
| LA REAL (escalera 25/08) | -2.02% | 477 | -964.68 EUR | 30/477 | -8.08 EUR |
| arranca despues (+8%) | -2.08% | 130 | -269.92 EUR | 20/130 | -10.00 EUR |
| arranca antes (+3%) | -2.10% | 153 | -320.60 EUR | 20/153 | -10.00 EUR |
| trailing suelto (7%) | -2.62% | 126 | -330.51 EUR | 18/126 | -10.00 EUR |
| sin trailing, solo stop | -2.95% | 118 | -347.88 EUR | 15/118 | -10.00 EUR |
| stop corto (5%) | -4.48% | 291 | -1304.94 EUR | 17/291 | -7.00 EUR |

**Como leerlo:** se ordena por MEDIA por operacion, que es lo unico
comparable: cada regla cierra un numero distinto de operaciones, asi
que la que mas aguanta acumula menos total aunque sea mejor. La
columna `Ops` dice sobre cuantas se calcula cada fila. Mira tambien
`Peor`: una regla que gana mas pero con caidas grandes puede no
compensar.

## Conjunto

- Media neta: **-2.02%**
- Aciertos (>= 5 EUR limpios): 30/477 (6%)
- Resultado acumulado ficticio: -964.68 EUR sobre 477 x 100 EUR

## Analisis por factor

Cada factor se parte en tres grupos segun su valor y se compara como
acabaron. Si el grupo ALTO no va mejor que el BAJO, ese factor no
predice; si va peor, esta restando.

| Factor | Grupo | Ops | Media | Buenas | Malas |
|---|---|---|---|---|---|---|
| nota global | bajo | 159 | -1.32 EUR | 6% | 33% |
| nota global | medio | 159 | -2.38 EUR | 6% | 47% |
| nota global | alto | 159 | -2.36 EUR | 6% | 51% |
| puesto en el ranking | bajo | 159 | -2.21 EUR | 6% | 48% |
| puesto en el ranking | medio | 159 | -1.88 EUR | 7% | 42% |
| puesto en el ranking | alto | 159 | -1.98 EUR | 6% | 40% |
| potencial hasta objetivo | bajo | 159 | -2.42 EUR | 6% | 43% |
| potencial hasta objetivo | medio | 159 | -2.46 EUR | 4% | 47% |
| potencial hasta objetivo | alto | 159 | -1.19 EUR | 9% | 40% |
| dispersion | bajo | 159 | -2.16 EUR | 6% | 47% |
| dispersion | medio | 159 | -2.02 EUR | 7% | 43% |
| dispersion | alto | 159 | -1.89 EUR | 6% | 40% |
| % compra fuerte | bajo | 150 | -1.84 EUR | 6% | 41% |
| % compra fuerte | medio | 150 | -2.08 EUR | 7% | 46% |
| % compra fuerte | alto | 151 | -2.13 EUR | 5% | 42% |
| momentum 30d | bajo | 159 | -1.89 EUR | 7% | 43% |
| momentum 30d | medio | 159 | -2.13 EUR | 9% | 46% |
| momentum 30d | alto | 159 | -2.05 EUR | 3% | 42% |
| fuerza relativa | bajo | 159 | -2.42 EUR | 6% | 50% |
| fuerza relativa | medio | 159 | -1.87 EUR | 9% | 43% |
| fuerza relativa | alto | 159 | -1.77 EUR | 4% | 38% |
| RSI | bajo | 159 | -1.95 EUR | 8% | 46% |
| RSI | medio | 159 | -2.10 EUR | 8% | 46% |
| RSI | alto | 159 | -2.02 EUR | 3% | 38% |
| volumen relativo | bajo | 153 | -1.66 EUR | 10% | 43% |
| volumen relativo | medio | 153 | -2.19 EUR | 3% | 41% |
| volumen relativo | alto | 154 | -2.10 EUR | 6% | 42% |
| volatilidad | bajo | 153 | -1.43 EUR | 7% | 35% |
| volatilidad | medio | 153 | -2.29 EUR | 6% | 44% |
| volatilidad | alto | 154 | -2.23 EUR | 6% | 47% |
| liquidez | bajo | 153 | -2.33 EUR | 6% | 46% |
| liquidez | medio | 153 | -1.40 EUR | 7% | 39% |
| liquidez | alto | 154 | -2.21 EUR | 6% | 42% |
| distancia max 52s | bajo | 153 | -1.27 EUR | 9% | 39% |
| distancia max 52s | medio | 153 | -2.02 EUR | 5% | 42% |
| distancia max 52s | alto | 154 | -2.65 EUR | 5% | 45% |
| consenso | buy | 339 | -2.18 EUR | 6% | 43% |
| consenso | strong_buy | 138 | -1.63 EUR | 7% | 45% |
| tendencia tecnica | alcista | 241 | -2.29 EUR | 5% | 44% |
| tendencia tecnica | mixta | 134 | -2.29 EUR | 5% | 47% |
| tendencia tecnica | bajista | 102 | -1.03 EUR | 10% | 37% |
| tendencia analistas | mejorando | 209 | -1.97 EUR | 7% | 44% |
| tendencia analistas | estable | 166 | -2.52 EUR | 7% | 48% |
| tendencia analistas | empeorando | 18 | -2.35 EUR | 6% | 50% |
| regimen de mercado | neutro | 195 | -2.01 EUR | 8% | 44% |
| regimen de mercado | adverso | 167 | -1.12 EUR | 7% | 32% |
| regimen de mercado | favorable | 115 | -3.36 EUR | 3% | 59% |
| catalizador | con catalizador | 17 | -1.74 EUR | 6% | 35% |
| catalizador | sin catalizador | 460 | -2.03 EUR | 6% | 44% |

### Que factor separa mas

Diferencia entre el grupo alto y el bajo. Positivo = mas valor
es mejor. Negativo = el factor esta al reves y penaliza acertar.

| Factor | Bajo | Alto | Diferencia |
|---|---|---|---|
| potencial hasta objetivo | -2.42 | -1.19 | **+1.23 EUR** |
| fuerza relativa | -2.42 | -1.77 | **+0.65 EUR** |
| dispersion | -2.16 | -1.89 | **+0.27 EUR** |
| puesto en el ranking | -2.21 | -1.98 | **+0.22 EUR** |
| liquidez | -2.33 | -2.21 | **+0.12 EUR** |
| RSI | -1.95 | -2.02 | **-0.08 EUR** |
| momentum 30d | -1.89 | -2.05 | **-0.16 EUR** |
| % compra fuerte | -1.84 | -2.13 | **-0.29 EUR** |
| volumen relativo | -1.66 | -2.10 | **-0.44 EUR** |
| volatilidad | -1.43 | -2.23 | **-0.80 EUR** |
| nota global | -1.32 | -2.36 | **-1.04 EUR** |
| distancia max 52s | -1.27 | -2.65 | **-1.38 EUR** |

Los de arriba merecen MAS peso; los de abajo, menos o al reves.
