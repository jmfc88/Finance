# Simulacion en paralelo

Actualizado: 2026-12-11 23:19 · dia 110 de ejecucion
Proxima revision de ponderacion en 10 dias.

- Operaciones cerradas: **469**
- Operaciones abiertas: 53

## Como acabaron

| Estado | Ops | % del total | Media |
|---|---|---|---|
| top | 6 | 1% | +17.71 EUR |
| beneficio | 24 | 5% | +8.67 EUR |
| flojo | 211 | 45% | +1.36 EUR |
| plano | 24 | 5% | -1.72 EUR |
| perdida | 113 | 24% | -7.29 EUR |
| nefasta | 91 | 19% | -7.48 EUR |

## Por tramo del ranking

| Franja | Ops | Media neta | Con 5 EUR+ | Llegaron al suelo | Sesiones |
|---|---|---|---|---|---|---|
| 1-10 | 88 | -2.08% | 5/88 (6%) | 17/88 | 9 |
| 11-20 | 118 | -2.17% | 9/118 (8%) | 22/118 | 9 |
| 21-30 | 263 | -1.93% | 16/263 (6%) | 51/263 | 9 |

## Contra el indice

Lo unico que dice si la seleccion vale. Perder un 2% con el indice
cayendo un 4% es GANARLE al mercado; perderlo con el indice subiendo
un 3% es un desastre. El numero suelto no significa nada.

| Franja | Ops | Operacion | Indice | Diferencia | Ganan al indice |
|---|---|---|---|---|---|
| 1-10 | 43 | -1.58% | -0.33% | **-1.24%** | 15/43 (35%) |
| 11-20 | 68 | -1.08% | -0.63% | **-0.45%** | 35/68 (51%) |
| 21-30 | 171 | -0.47% | -0.61% | **+0.13%** | 89/171 (52%) |

**En conjunto:** -0.79% de media frente a -0.57% del indice, una diferencia de **-0.22%**. 139 de 282 operaciones (49%) batieron a su indice.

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
| escalera + stop vol x4 | -0.52% | 255 | -133.46 EUR | 23/255 | -10.91 EUR |
| trailing pegado (3%) | -0.62% | 187 | -115.19 EUR | 27/187 | -10.00 EUR |
| escalera + stop vol x2.5 | -1.45% | 289 | -418.69 EUR | 18/289 | -10.63 EUR |
| escalera + stop vol x3 | -1.57% | 284 | -444.99 EUR | 18/284 | -12.76 EUR |
| actual (8% / +5% / 5%) | -1.96% | 140 | -274.89 EUR | 20/140 | -10.00 EUR |
| LA REAL (escalera 25/08) | -2.02% | 469 | -945.57 EUR | 30/469 | -8.08 EUR |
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

- Media neta: **-2.02%**
- Aciertos (>= 5 EUR limpios): 30/469 (6%)
- Resultado acumulado ficticio: -945.57 EUR sobre 469 x 100 EUR

## Analisis por factor

Cada factor se parte en tres grupos segun su valor y se compara como
acabaron. Si el grupo ALTO no va mejor que el BAJO, ese factor no
predice; si va peor, esta restando.

| Factor | Grupo | Ops | Media | Buenas | Malas |
|---|---|---|---|---|---|---|
| nota global | bajo | 156 | -1.19 EUR | 6% | 31% |
| nota global | medio | 156 | -2.51 EUR | 6% | 48% |
| nota global | alto | 157 | -2.35 EUR | 6% | 51% |
| puesto en el ranking | bajo | 156 | -2.29 EUR | 6% | 49% |
| puesto en el ranking | medio | 156 | -1.87 EUR | 7% | 42% |
| puesto en el ranking | alto | 157 | -1.89 EUR | 6% | 39% |
| potencial hasta objetivo | bajo | 156 | -2.37 EUR | 6% | 43% |
| potencial hasta objetivo | medio | 156 | -2.47 EUR | 4% | 47% |
| potencial hasta objetivo | alto | 157 | -1.22 EUR | 10% | 40% |
| dispersion | bajo | 156 | -2.18 EUR | 6% | 47% |
| dispersion | medio | 156 | -2.10 EUR | 7% | 44% |
| dispersion | alto | 157 | -1.77 EUR | 6% | 39% |
| % compra fuerte | bajo | 147 | -1.88 EUR | 5% | 41% |
| % compra fuerte | medio | 147 | -2.00 EUR | 8% | 46% |
| % compra fuerte | alto | 149 | -2.16 EUR | 5% | 42% |
| momentum 30d | bajo | 156 | -1.99 EUR | 6% | 44% |
| momentum 30d | medio | 156 | -2.00 EUR | 9% | 45% |
| momentum 30d | alto | 157 | -2.05 EUR | 4% | 42% |
| fuerza relativa | bajo | 156 | -2.43 EUR | 6% | 50% |
| fuerza relativa | medio | 156 | -1.87 EUR | 9% | 43% |
| fuerza relativa | alto | 157 | -1.75 EUR | 4% | 38% |
| RSI | bajo | 156 | -1.83 EUR | 8% | 45% |
| RSI | medio | 156 | -2.17 EUR | 8% | 47% |
| RSI | alto | 157 | -2.05 EUR | 3% | 39% |
| volumen relativo | bajo | 150 | -1.65 EUR | 10% | 43% |
| volumen relativo | medio | 150 | -2.19 EUR | 3% | 41% |
| volumen relativo | alto | 152 | -2.08 EUR | 6% | 42% |
| volatilidad | bajo | 150 | -1.38 EUR | 7% | 35% |
| volatilidad | medio | 150 | -2.31 EUR | 6% | 45% |
| volatilidad | alto | 152 | -2.24 EUR | 6% | 47% |
| liquidez | bajo | 150 | -2.34 EUR | 6% | 46% |
| liquidez | medio | 150 | -1.37 EUR | 7% | 38% |
| liquidez | alto | 152 | -2.21 EUR | 6% | 43% |
| distancia max 52s | bajo | 150 | -1.20 EUR | 9% | 39% |
| distancia max 52s | medio | 150 | -2.08 EUR | 5% | 43% |
| distancia max 52s | alto | 152 | -2.64 EUR | 5% | 45% |
| consenso | buy | 335 | -2.16 EUR | 6% | 43% |
| consenso | strong_buy | 134 | -1.66 EUR | 7% | 46% |
| tendencia tecnica | alcista | 235 | -2.30 EUR | 6% | 44% |
| tendencia tecnica | mixta | 132 | -2.27 EUR | 5% | 47% |
| tendencia tecnica | bajista | 102 | -1.03 EUR | 10% | 37% |
| tendencia analistas | mejorando | 206 | -1.98 EUR | 7% | 44% |
| tendencia analistas | estable | 161 | -2.49 EUR | 7% | 48% |
| tendencia analistas | empeorando | 18 | -2.35 EUR | 6% | 50% |
| regimen de mercado | neutro | 192 | -1.96 EUR | 8% | 43% |
| regimen de mercado | adverso | 162 | -1.13 EUR | 7% | 33% |
| regimen de mercado | favorable | 115 | -3.36 EUR | 3% | 59% |
| catalizador | con catalizador | 17 | -1.74 EUR | 6% | 35% |
| catalizador | sin catalizador | 452 | -2.03 EUR | 6% | 44% |

### Que factor separa mas

Diferencia entre el grupo alto y el bajo. Positivo = mas valor
es mejor. Negativo = el factor esta al reves y penaliza acertar.

| Factor | Bajo | Alto | Diferencia |
|---|---|---|---|
| potencial hasta objetivo | -2.37 | -1.22 | **+1.16 EUR** |
| fuerza relativa | -2.43 | -1.75 | **+0.68 EUR** |
| dispersion | -2.18 | -1.77 | **+0.41 EUR** |
| puesto en el ranking | -2.29 | -1.89 | **+0.40 EUR** |
| liquidez | -2.34 | -2.21 | **+0.13 EUR** |
| momentum 30d | -1.99 | -2.05 | **-0.06 EUR** |
| RSI | -1.83 | -2.05 | **-0.22 EUR** |
| % compra fuerte | -1.88 | -2.16 | **-0.28 EUR** |
| volumen relativo | -1.65 | -2.08 | **-0.43 EUR** |
| volatilidad | -1.38 | -2.24 | **-0.87 EUR** |
| nota global | -1.19 | -2.35 | **-1.16 EUR** |
| distancia max 52s | -1.20 | -2.64 | **-1.44 EUR** |

Los de arriba merecen MAS peso; los de abajo, menos o al reves.
