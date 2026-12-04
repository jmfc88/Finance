# Simulacion en paralelo

Actualizado: 2026-12-04 21:30 · dia 103 de ejecucion
Proxima revision de ponderacion en 2 dias.

- Operaciones cerradas: **427**
- Operaciones abiertas: 66

## Como acabaron

| Estado | Ops | % del total | Media |
|---|---|---|---|
| top | 4 | 1% | +16.71 EUR |
| beneficio | 18 | 4% | +8.53 EUR |
| flojo | 191 | 45% | +1.35 EUR |
| plano | 22 | 5% | -1.74 EUR |
| perdida | 105 | 25% | -7.31 EUR |
| nefasta | 87 | 20% | -7.45 EUR |

## Por tramo del ranking

| Franja | Ops | Media neta | Con 5 EUR+ | Llegaron al suelo | Sesiones |
|---|---|---|---|---|---|---|
| 1-10 | 83 | -2.07% | 5/83 (6%) | 16/83 | 9 |
| 11-20 | 109 | -2.30% | 8/109 (7%) | 19/109 | 9 |
| 21-30 | 235 | -2.36% | 9/235 (4%) | 38/235 | 9 |

## Contra el indice

Lo unico que dice si la seleccion vale. Perder un 2% con el indice
cayendo un 4% es GANARLE al mercado; perderlo con el indice subiendo
un 3% es un desastre. El numero suelto no significa nada.

| Franja | Ops | Operacion | Indice | Diferencia | Ganan al indice |
|---|---|---|---|---|---|
| 1-10 | 38 | -1.50% | -0.54% | **-0.96%** | 13/38 (34%) |
| 11-20 | 59 | -1.16% | -0.61% | **-0.55%** | 31/59 (53%) |
| 21-30 | 144 | -0.94% | -0.24% | **-0.71%** | 69/144 (48%) |

**En conjunto:** -1.08% de media frente a -0.38% del indice, una diferencia de **-0.71%**. 113 de 241 operaciones (47%) batieron a su indice.

La seleccion NO esta aportando: habria salido mejor comprar el
indice. Aqui si toca revisar la ponderacion del scoring.


**Como leerlo:** si la fila `top` no supera claramente a `media` y
`cola`, el score NO esta ordenando bien y hay que revisar los pesos.

## Por motivo de salida

- **plazo maximo**: 66 operaciones, media -0.33%

## Comparacion de reglas de salida

Todas sobre las MISMAS operaciones y los mismos dias.

| Regla | Media | Ops | Total | Aciertos | Peor |
|---|---|---|---|---|---|
| escalera + stop vol x4 | -0.80% | 218 | -174.01 EUR | 16/218 | -10.91 EUR |
| trailing pegado (3%) | -1.27% | 163 | -206.52 EUR | 20/163 | -10.00 EUR |
| escalera + stop vol x2.5 | -1.56% | 248 | -386.74 EUR | 14/248 | -10.63 EUR |
| escalera + stop vol x3 | -1.64% | 243 | -398.19 EUR | 14/243 | -12.76 EUR |
| LA REAL (escalera 25/08) | -2.29% | 427 | -976.67 EUR | 22/427 | -8.08 EUR |
| actual (8% / +5% / 5%) | -2.73% | 124 | -338.99 EUR | 15/124 | -10.00 EUR |
| arranca antes (+3%) | -2.79% | 134 | -373.94 EUR | 15/134 | -10.00 EUR |
| arranca despues (+8%) | -2.89% | 114 | -328.91 EUR | 15/114 | -10.00 EUR |
| trailing suelto (7%) | -3.30% | 113 | -373.11 EUR | 14/113 | -10.00 EUR |
| sin trailing, solo stop | -3.63% | 106 | -385.31 EUR | 12/106 | -10.00 EUR |
| stop corto (5%) | -4.72% | 259 | -1221.87 EUR | 14/259 | -7.00 EUR |

**Como leerlo:** se ordena por MEDIA por operacion, que es lo unico
comparable: cada regla cierra un numero distinto de operaciones, asi
que la que mas aguanta acumula menos total aunque sea mejor. La
columna `Ops` dice sobre cuantas se calcula cada fila. Mira tambien
`Peor`: una regla que gana mas pero con caidas grandes puede no
compensar.

## Conjunto

- Media neta: **-2.29%**
- Aciertos (>= 5 EUR limpios): 22/427 (5%)
- Resultado acumulado ficticio: -976.67 EUR sobre 427 x 100 EUR

## Analisis por factor

Cada factor se parte en tres grupos segun su valor y se compara como
acabaron. Si el grupo ALTO no va mejor que el BAJO, ese factor no
predice; si va peor, esta restando.

| Factor | Grupo | Ops | Media | Buenas | Malas |
|---|---|---|---|---|---|---|
| nota global | bajo | 142 | -1.54 EUR | 4% | 33% |
| nota global | medio | 142 | -2.95 EUR | 4% | 50% |
| nota global | alto | 143 | -2.37 EUR | 7% | 52% |
| puesto en el ranking | bajo | 142 | -2.21 EUR | 6% | 48% |
| puesto en el ranking | medio | 142 | -2.53 EUR | 6% | 47% |
| puesto en el ranking | alto | 143 | -2.12 EUR | 4% | 40% |
| potencial hasta objetivo | bajo | 142 | -2.50 EUR | 5% | 44% |
| potencial hasta objetivo | medio | 142 | -2.64 EUR | 4% | 48% |
| potencial hasta objetivo | alto | 143 | -1.73 EUR | 7% | 43% |
| dispersion | bajo | 142 | -2.20 EUR | 6% | 48% |
| dispersion | medio | 142 | -2.69 EUR | 4% | 46% |
| dispersion | alto | 143 | -1.97 EUR | 6% | 41% |
| % compra fuerte | bajo | 134 | -2.48 EUR | 4% | 44% |
| % compra fuerte | medio | 134 | -1.91 EUR | 7% | 44% |
| % compra fuerte | alto | 135 | -2.44 EUR | 4% | 44% |
| momentum 30d | bajo | 142 | -2.11 EUR | 6% | 44% |
| momentum 30d | medio | 142 | -2.20 EUR | 7% | 45% |
| momentum 30d | alto | 143 | -2.55 EUR | 2% | 45% |
| fuerza relativa | bajo | 142 | -2.57 EUR | 6% | 51% |
| fuerza relativa | medio | 142 | -2.13 EUR | 7% | 44% |
| fuerza relativa | alto | 143 | -2.17 EUR | 3% | 40% |
| RSI | bajo | 142 | -2.17 EUR | 6% | 46% |
| RSI | medio | 142 | -2.46 EUR | 6% | 48% |
| RSI | alto | 143 | -2.23 EUR | 3% | 41% |
| volumen relativo | bajo | 136 | -1.82 EUR | 9% | 44% |
| volumen relativo | medio | 136 | -2.33 EUR | 3% | 43% |
| volumen relativo | alto | 138 | -2.61 EUR | 4% | 44% |
| volatilidad | bajo | 136 | -1.70 EUR | 7% | 38% |
| volatilidad | medio | 136 | -2.07 EUR | 6% | 42% |
| volatilidad | alto | 138 | -2.99 EUR | 3% | 51% |
| liquidez | bajo | 136 | -2.44 EUR | 5% | 46% |
| liquidez | medio | 136 | -2.08 EUR | 5% | 42% |
| liquidez | alto | 138 | -2.24 EUR | 5% | 43% |
| distancia max 52s | bajo | 136 | -1.79 EUR | 6% | 40% |
| distancia max 52s | medio | 136 | -2.14 EUR | 5% | 44% |
| distancia max 52s | alto | 138 | -2.82 EUR | 4% | 46% |
| consenso | buy | 305 | -2.30 EUR | 5% | 44% |
| consenso | strong_buy | 122 | -2.27 EUR | 6% | 48% |
| tendencia tecnica | alcista | 211 | -2.60 EUR | 5% | 46% |
| tendencia tecnica | mixta | 122 | -2.46 EUR | 4% | 48% |
| tendencia tecnica | bajista | 94 | -1.37 EUR | 7% | 38% |
| tendencia analistas | mejorando | 190 | -2.32 EUR | 5% | 45% |
| tendencia analistas | estable | 146 | -2.62 EUR | 6% | 49% |
| tendencia analistas | empeorando | 18 | -2.35 EUR | 6% | 50% |
| regimen de mercado | neutro | 184 | -2.02 EUR | 8% | 44% |
| regimen de mercado | adverso | 128 | -1.71 EUR | 3% | 34% |
| regimen de mercado | favorable | 115 | -3.36 EUR | 3% | 59% |
| catalizador | con catalizador | 17 | -1.74 EUR | 6% | 35% |
| catalizador | sin catalizador | 410 | -2.31 EUR | 5% | 45% |

### Que factor separa mas

Diferencia entre el grupo alto y el bajo. Positivo = mas valor
es mejor. Negativo = el factor esta al reves y penaliza acertar.

| Factor | Bajo | Alto | Diferencia |
|---|---|---|---|
| potencial hasta objetivo | -2.50 | -1.73 | **+0.77 EUR** |
| fuerza relativa | -2.57 | -2.17 | **+0.40 EUR** |
| dispersion | -2.20 | -1.97 | **+0.22 EUR** |
| liquidez | -2.44 | -2.24 | **+0.20 EUR** |
| puesto en el ranking | -2.21 | -2.12 | **+0.09 EUR** |
| % compra fuerte | -2.48 | -2.44 | **+0.04 EUR** |
| RSI | -2.17 | -2.23 | **-0.06 EUR** |
| momentum 30d | -2.11 | -2.55 | **-0.44 EUR** |
| volumen relativo | -1.82 | -2.61 | **-0.79 EUR** |
| nota global | -1.54 | -2.37 | **-0.82 EUR** |
| distancia max 52s | -1.79 | -2.82 | **-1.03 EUR** |
| volatilidad | -1.70 | -2.99 | **-1.29 EUR** |

Los de arriba merecen MAS peso; los de abajo, menos o al reves.
