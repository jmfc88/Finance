# Simulacion en paralelo

Actualizado: 2026-12-16 08:32 · dia 115 de ejecucion
Proxima revision de ponderacion en 5 dias.

- Operaciones cerradas: **479**
- Operaciones abiertas: 57

## Como acabaron

| Estado | Ops | % del total | Media |
|---|---|---|---|
| top | 6 | 1% | +17.71 EUR |
| beneficio | 24 | 5% | +8.67 EUR |
| flojo | 215 | 45% | +1.35 EUR |
| plano | 25 | 5% | -1.72 EUR |
| perdida | 117 | 24% | -7.29 EUR |
| nefasta | 92 | 19% | -7.49 EUR |

## Por tramo del ranking

| Franja | Ops | Media neta | Con 5 EUR+ | Llegaron al suelo | Sesiones |
|---|---|---|---|---|---|---|
| 1-10 | 92 | -2.11% | 5/92 (5%) | 18/92 | 9 |
| 11-20 | 119 | -2.14% | 9/119 (8%) | 22/119 | 9 |
| 21-30 | 268 | -1.99% | 16/268 (6%) | 51/268 | 9 |

## Contra el indice

Lo unico que dice si la seleccion vale. Perder un 2% con el indice
cayendo un 4% es GANARLE al mercado; perderlo con el indice subiendo
un 3% es un desastre. El numero suelto no significa nada.

| Franja | Ops | Operacion | Indice | Diferencia | Ganan al indice |
|---|---|---|---|---|---|
| 1-10 | 47 | -1.68% | -0.49% | **-1.19%** | 17/47 (36%) |
| 11-20 | 69 | -1.05% | -0.64% | **-0.41%** | 36/69 (52%) |
| 21-30 | 176 | -0.60% | -0.69% | **+0.09%** | 91/176 (52%) |

**En conjunto:** -0.88% de media frente a -0.65% del indice, una diferencia de **-0.23%**. 144 de 292 operaciones (49%) batieron a su indice.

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
| escalera + stop vol x4 | -0.58% | 263 | -153.25 EUR | 23/263 | -10.91 EUR |
| trailing pegado (3%) | -0.65% | 189 | -122.14 EUR | 27/189 | -10.00 EUR |
| escalera + stop vol x2.5 | -1.49% | 299 | -444.56 EUR | 18/299 | -10.63 EUR |
| escalera + stop vol x3 | -1.61% | 294 | -473.05 EUR | 18/294 | -12.76 EUR |
| actual (8% / +5% / 5%) | -1.98% | 142 | -281.84 EUR | 20/142 | -10.00 EUR |
| LA REAL (escalera 25/08) | -2.05% | 479 | -980.84 EUR | 30/479 | -8.08 EUR |
| arranca despues (+8%) | -2.08% | 130 | -269.92 EUR | 20/130 | -10.00 EUR |
| arranca antes (+3%) | -2.10% | 153 | -320.60 EUR | 20/153 | -10.00 EUR |
| trailing suelto (7%) | -2.62% | 126 | -330.51 EUR | 18/126 | -10.00 EUR |
| sin trailing, solo stop | -2.95% | 118 | -347.88 EUR | 15/118 | -10.00 EUR |
| stop corto (5%) | -4.50% | 293 | -1318.94 EUR | 17/293 | -7.00 EUR |

**Como leerlo:** se ordena por MEDIA por operacion, que es lo unico
comparable: cada regla cierra un numero distinto de operaciones, asi
que la que mas aguanta acumula menos total aunque sea mejor. La
columna `Ops` dice sobre cuantas se calcula cada fila. Mira tambien
`Peor`: una regla que gana mas pero con caidas grandes puede no
compensar.

## Conjunto

- Media neta: **-2.05%**
- Aciertos (>= 5 EUR limpios): 30/479 (6%)
- Resultado acumulado ficticio: -980.84 EUR sobre 479 x 100 EUR

## Analisis por factor

Cada factor se parte en tres grupos segun su valor y se compara como
acabaron. Si el grupo ALTO no va mejor que el BAJO, ese factor no
predice; si va peor, esta restando.

| Factor | Grupo | Ops | Media | Buenas | Malas |
|---|---|---|---|---|---|---|
| nota global | bajo | 159 | -1.32 EUR | 6% | 33% |
| nota global | medio | 159 | -2.44 EUR | 6% | 47% |
| nota global | alto | 161 | -2.38 EUR | 6% | 51% |
| puesto en el ranking | bajo | 159 | -2.21 EUR | 6% | 48% |
| puesto en el ranking | medio | 159 | -2.01 EUR | 7% | 43% |
| puesto en el ranking | alto | 161 | -1.93 EUR | 6% | 39% |
| potencial hasta objetivo | bajo | 159 | -2.42 EUR | 6% | 43% |
| potencial hasta objetivo | medio | 159 | -2.46 EUR | 4% | 47% |
| potencial hasta objetivo | alto | 161 | -1.27 EUR | 9% | 40% |
| dispersion | bajo | 159 | -2.16 EUR | 6% | 47% |
| dispersion | medio | 159 | -2.08 EUR | 7% | 44% |
| dispersion | alto | 161 | -1.91 EUR | 6% | 40% |
| % compra fuerte | bajo | 151 | -1.88 EUR | 6% | 41% |
| % compra fuerte | medio | 151 | -2.05 EUR | 7% | 46% |
| % compra fuerte | alto | 151 | -2.19 EUR | 5% | 42% |
| momentum 30d | bajo | 159 | -1.89 EUR | 7% | 43% |
| momentum 30d | medio | 159 | -2.13 EUR | 9% | 46% |
| momentum 30d | alto | 161 | -2.13 EUR | 3% | 42% |
| fuerza relativa | bajo | 159 | -2.42 EUR | 6% | 50% |
| fuerza relativa | medio | 159 | -1.93 EUR | 9% | 43% |
| fuerza relativa | alto | 161 | -1.80 EUR | 4% | 38% |
| RSI | bajo | 159 | -1.95 EUR | 8% | 46% |
| RSI | medio | 159 | -2.17 EUR | 8% | 47% |
| RSI | alto | 161 | -2.03 EUR | 3% | 39% |
| volumen relativo | bajo | 154 | -1.64 EUR | 10% | 43% |
| volumen relativo | medio | 154 | -2.23 EUR | 3% | 42% |
| volumen relativo | alto | 154 | -2.16 EUR | 6% | 43% |
| volatilidad | bajo | 154 | -1.47 EUR | 7% | 36% |
| volatilidad | medio | 154 | -2.33 EUR | 6% | 45% |
| volatilidad | alto | 154 | -2.23 EUR | 6% | 47% |
| liquidez | bajo | 154 | -2.31 EUR | 6% | 45% |
| liquidez | medio | 154 | -1.50 EUR | 7% | 40% |
| liquidez | alto | 154 | -2.21 EUR | 6% | 42% |
| distancia max 52s | bajo | 154 | -1.32 EUR | 9% | 40% |
| distancia max 52s | medio | 154 | -2.00 EUR | 5% | 42% |
| distancia max 52s | alto | 154 | -2.71 EUR | 5% | 45% |
| consenso | buy | 341 | -2.22 EUR | 6% | 43% |
| consenso | strong_buy | 138 | -1.63 EUR | 7% | 45% |
| tendencia tecnica | alcista | 242 | -2.32 EUR | 5% | 44% |
| tendencia tecnica | mixta | 135 | -2.33 EUR | 5% | 47% |
| tendencia tecnica | bajista | 102 | -1.03 EUR | 10% | 37% |
| tendencia analistas | mejorando | 210 | -2.00 EUR | 7% | 44% |
| tendencia analistas | estable | 167 | -2.55 EUR | 7% | 49% |
| tendencia analistas | empeorando | 18 | -2.35 EUR | 6% | 50% |
| regimen de mercado | neutro | 196 | -2.04 EUR | 8% | 44% |
| regimen de mercado | adverso | 168 | -1.16 EUR | 7% | 33% |
| regimen de mercado | favorable | 115 | -3.36 EUR | 3% | 59% |
| catalizador | con catalizador | 17 | -1.74 EUR | 6% | 35% |
| catalizador | sin catalizador | 462 | -2.06 EUR | 6% | 44% |

### Que factor separa mas

Diferencia entre el grupo alto y el bajo. Positivo = mas valor
es mejor. Negativo = el factor esta al reves y penaliza acertar.

| Factor | Bajo | Alto | Diferencia |
|---|---|---|---|
| potencial hasta objetivo | -2.42 | -1.27 | **+1.15 EUR** |
| fuerza relativa | -2.42 | -1.80 | **+0.63 EUR** |
| puesto en el ranking | -2.21 | -1.93 | **+0.27 EUR** |
| dispersion | -2.16 | -1.91 | **+0.25 EUR** |
| liquidez | -2.31 | -2.21 | **+0.10 EUR** |
| RSI | -1.95 | -2.03 | **-0.08 EUR** |
| momentum 30d | -1.89 | -2.13 | **-0.24 EUR** |
| % compra fuerte | -1.88 | -2.19 | **-0.31 EUR** |
| volumen relativo | -1.64 | -2.16 | **-0.52 EUR** |
| volatilidad | -1.47 | -2.23 | **-0.76 EUR** |
| nota global | -1.32 | -2.38 | **-1.05 EUR** |
| distancia max 52s | -1.32 | -2.71 | **-1.39 EUR** |

Los de arriba merecen MAS peso; los de abajo, menos o al reves.
