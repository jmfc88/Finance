# Simulacion en paralelo

Actualizado: 2026-12-15 10:48 · dia 114 de ejecucion
Proxima revision de ponderacion en 6 dias.

- Operaciones cerradas: **474**
- Operaciones abiertas: 55

## Como acabaron

| Estado | Ops | % del total | Media |
|---|---|---|---|
| top | 6 | 1% | +17.71 EUR |
| beneficio | 24 | 5% | +8.67 EUR |
| flojo | 214 | 45% | +1.35 EUR |
| plano | 25 | 5% | -1.72 EUR |
| perdida | 114 | 24% | -7.27 EUR |
| nefasta | 91 | 19% | -7.48 EUR |

## Por tramo del ranking

| Franja | Ops | Media neta | Con 5 EUR+ | Llegaron al suelo | Sesiones |
|---|---|---|---|---|---|---|
| 1-10 | 90 | -2.07% | 5/90 (6%) | 17/90 | 9 |
| 11-20 | 119 | -2.14% | 9/119 (8%) | 22/119 | 9 |
| 21-30 | 265 | -1.92% | 16/265 (6%) | 51/265 | 9 |

## Contra el indice

Lo unico que dice si la seleccion vale. Perder un 2% con el indice
cayendo un 4% es GANARLE al mercado; perderlo con el indice subiendo
un 3% es un desastre. El numero suelto no significa nada.

| Franja | Ops | Operacion | Indice | Diferencia | Ganan al indice |
|---|---|---|---|---|---|
| 1-10 | 45 | -1.59% | -0.41% | **-1.19%** | 16/45 (36%) |
| 11-20 | 69 | -1.05% | -0.64% | **-0.41%** | 36/69 (52%) |
| 21-30 | 173 | -0.47% | -0.63% | **+0.16%** | 91/173 (53%) |

**En conjunto:** -0.79% de media frente a -0.60% del indice, una diferencia de **-0.19%**. 143 de 287 operaciones (50%) batieron a su indice.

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
| escalera + stop vol x4 | -0.53% | 260 | -137.44 EUR | 23/260 | -10.91 EUR |
| trailing pegado (3%) | -0.65% | 189 | -122.14 EUR | 27/189 | -10.00 EUR |
| escalera + stop vol x2.5 | -1.44% | 294 | -423.82 EUR | 18/294 | -10.63 EUR |
| escalera + stop vol x3 | -1.55% | 289 | -447.96 EUR | 18/289 | -12.76 EUR |
| actual (8% / +5% / 5%) | -1.98% | 142 | -281.84 EUR | 20/142 | -10.00 EUR |
| LA REAL (escalera 25/08) | -2.00% | 474 | -949.52 EUR | 30/474 | -8.08 EUR |
| arranca despues (+8%) | -2.08% | 130 | -269.92 EUR | 20/130 | -10.00 EUR |
| arranca antes (+3%) | -2.10% | 153 | -320.60 EUR | 20/153 | -10.00 EUR |
| trailing suelto (7%) | -2.62% | 126 | -330.51 EUR | 18/126 | -10.00 EUR |
| sin trailing, solo stop | -2.95% | 118 | -347.88 EUR | 15/118 | -10.00 EUR |
| stop corto (5%) | -4.47% | 289 | -1290.94 EUR | 17/289 | -7.00 EUR |

**Como leerlo:** se ordena por MEDIA por operacion, que es lo unico
comparable: cada regla cierra un numero distinto de operaciones, asi
que la que mas aguanta acumula menos total aunque sea mejor. La
columna `Ops` dice sobre cuantas se calcula cada fila. Mira tambien
`Peor`: una regla que gana mas pero con caidas grandes puede no
compensar.

## Conjunto

- Media neta: **-2.00%**
- Aciertos (>= 5 EUR limpios): 30/474 (6%)
- Resultado acumulado ficticio: -949.52 EUR sobre 474 x 100 EUR

## Analisis por factor

Cada factor se parte en tres grupos segun su valor y se compara como
acabaron. Si el grupo ALTO no va mejor que el BAJO, ese factor no
predice; si va peor, esta restando.

| Factor | Grupo | Ops | Media | Buenas | Malas |
|---|---|---|---|---|---|---|
| nota global | bajo | 158 | -1.28 EUR | 6% | 32% |
| nota global | medio | 158 | -2.35 EUR | 6% | 46% |
| nota global | alto | 158 | -2.38 EUR | 6% | 51% |
| puesto en el ranking | bajo | 158 | -2.23 EUR | 6% | 49% |
| puesto en el ranking | medio | 158 | -1.91 EUR | 7% | 42% |
| puesto en el ranking | alto | 158 | -1.87 EUR | 6% | 39% |
| potencial hasta objetivo | bajo | 158 | -2.39 EUR | 6% | 43% |
| potencial hasta objetivo | medio | 158 | -2.42 EUR | 4% | 47% |
| potencial hasta objetivo | alto | 158 | -1.20 EUR | 9% | 40% |
| dispersion | bajo | 158 | -2.18 EUR | 6% | 47% |
| dispersion | medio | 158 | -2.04 EUR | 7% | 44% |
| dispersion | alto | 158 | -1.79 EUR | 6% | 39% |
| % compra fuerte | bajo | 149 | -1.80 EUR | 6% | 40% |
| % compra fuerte | medio | 149 | -2.03 EUR | 7% | 46% |
| % compra fuerte | alto | 150 | -2.16 EUR | 5% | 42% |
| momentum 30d | bajo | 158 | -1.90 EUR | 7% | 43% |
| momentum 30d | medio | 158 | -2.02 EUR | 9% | 45% |
| momentum 30d | alto | 158 | -2.09 EUR | 3% | 42% |
| fuerza relativa | bajo | 158 | -2.45 EUR | 6% | 50% |
| fuerza relativa | medio | 158 | -1.79 EUR | 9% | 42% |
| fuerza relativa | alto | 158 | -1.77 EUR | 4% | 38% |
| RSI | bajo | 158 | -1.91 EUR | 8% | 46% |
| RSI | medio | 158 | -2.06 EUR | 8% | 46% |
| RSI | alto | 158 | -2.04 EUR | 3% | 39% |
| volumen relativo | bajo | 152 | -1.68 EUR | 10% | 43% |
| volumen relativo | medio | 152 | -2.15 EUR | 3% | 41% |
| volumen relativo | alto | 153 | -2.06 EUR | 6% | 42% |
| volatilidad | bajo | 152 | -1.38 EUR | 7% | 35% |
| volatilidad | medio | 152 | -2.35 EUR | 6% | 45% |
| volatilidad | alto | 153 | -2.16 EUR | 6% | 46% |
| liquidez | bajo | 152 | -2.30 EUR | 6% | 45% |
| liquidez | medio | 152 | -1.36 EUR | 7% | 38% |
| liquidez | alto | 153 | -2.23 EUR | 6% | 42% |
| distancia max 52s | bajo | 152 | -1.23 EUR | 9% | 39% |
| distancia max 52s | medio | 152 | -1.98 EUR | 5% | 42% |
| distancia max 52s | alto | 153 | -2.68 EUR | 5% | 45% |
| consenso | buy | 337 | -2.15 EUR | 6% | 42% |
| consenso | strong_buy | 137 | -1.65 EUR | 7% | 45% |
| tendencia tecnica | alcista | 239 | -2.28 EUR | 5% | 44% |
| tendencia tecnica | mixta | 133 | -2.25 EUR | 5% | 47% |
| tendencia tecnica | bajista | 102 | -1.03 EUR | 10% | 37% |
| tendencia analistas | mejorando | 209 | -1.97 EUR | 7% | 44% |
| tendencia analistas | estable | 163 | -2.47 EUR | 7% | 48% |
| tendencia analistas | empeorando | 18 | -2.35 EUR | 6% | 50% |
| regimen de mercado | neutro | 193 | -1.94 EUR | 8% | 43% |
| regimen de mercado | adverso | 166 | -1.13 EUR | 7% | 33% |
| regimen de mercado | favorable | 115 | -3.36 EUR | 3% | 59% |
| catalizador | con catalizador | 17 | -1.74 EUR | 6% | 35% |
| catalizador | sin catalizador | 457 | -2.01 EUR | 6% | 44% |

### Que factor separa mas

Diferencia entre el grupo alto y el bajo. Positivo = mas valor
es mejor. Negativo = el factor esta al reves y penaliza acertar.

| Factor | Bajo | Alto | Diferencia |
|---|---|---|---|
| potencial hasta objetivo | -2.39 | -1.20 | **+1.18 EUR** |
| fuerza relativa | -2.45 | -1.77 | **+0.67 EUR** |
| dispersion | -2.18 | -1.79 | **+0.39 EUR** |
| puesto en el ranking | -2.23 | -1.87 | **+0.35 EUR** |
| liquidez | -2.30 | -2.23 | **+0.06 EUR** |
| RSI | -1.91 | -2.04 | **-0.14 EUR** |
| momentum 30d | -1.90 | -2.09 | **-0.18 EUR** |
| % compra fuerte | -1.80 | -2.16 | **-0.36 EUR** |
| volumen relativo | -1.68 | -2.06 | **-0.38 EUR** |
| volatilidad | -1.38 | -2.16 | **-0.78 EUR** |
| nota global | -1.28 | -2.38 | **-1.10 EUR** |
| distancia max 52s | -1.23 | -2.68 | **-1.45 EUR** |

Los de arriba merecen MAS peso; los de abajo, menos o al reves.
