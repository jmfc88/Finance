# Simulacion en paralelo

Actualizado: 2026-12-09 05:48 · dia 108 de ejecucion
Proxima revision de ponderacion en 12 dias.

- Operaciones cerradas: **437**
- Operaciones abiertas: 70

## Como acabaron

| Estado | Ops | % del total | Media |
|---|---|---|---|
| top | 4 | 1% | +16.71 EUR |
| beneficio | 18 | 4% | +8.53 EUR |
| flojo | 198 | 45% | +1.37 EUR |
| plano | 23 | 5% | -1.73 EUR |
| perdida | 105 | 24% | -7.31 EUR |
| nefasta | 89 | 20% | -7.47 EUR |

## Por tramo del ranking

| Franja | Ops | Media neta | Con 5 EUR+ | Llegaron al suelo | Sesiones |
|---|---|---|---|---|---|---|
| 1-10 | 85 | -2.11% | 5/85 (6%) | 16/85 | 9 |
| 11-20 | 112 | -2.19% | 8/112 (7%) | 20/112 | 9 |
| 21-30 | 240 | -2.32% | 9/240 (4%) | 40/240 | 9 |

## Contra el indice

Lo unico que dice si la seleccion vale. Perder un 2% con el indice
cayendo un 4% es GANARLE al mercado; perderlo con el indice subiendo
un 3% es un desastre. El numero suelto no significa nada.

| Franja | Ops | Operacion | Indice | Diferencia | Ganan al indice |
|---|---|---|---|---|---|
| 1-10 | 40 | -1.60% | -0.37% | **-1.23%** | 13/40 (32%) |
| 11-20 | 62 | -1.01% | -0.58% | **-0.43%** | 33/62 (53%) |
| 21-30 | 148 | -0.88% | -0.25% | **-0.62%** | 72/148 (49%) |

**En conjunto:** -1.03% de media frente a -0.35% del indice, una diferencia de **-0.67%**. 118 de 250 operaciones (47%) batieron a su indice.

La seleccion NO esta aportando: habria salido mejor comprar el
indice. Aqui si toca revisar la ponderacion del scoring.


**Como leerlo:** si la fila `top` no supera claramente a `media` y
`cola`, el score NO esta ordenando bien y hay que revisar los pesos.

## Por motivo de salida

- **plazo maximo**: 70 operaciones, media -0.23%

## Comparacion de reglas de salida

Todas sobre las MISMAS operaciones y los mismos dias.

| Regla | Media | Ops | Total | Aciertos | Peor |
|---|---|---|---|---|---|
| escalera + stop vol x4 | -0.77% | 226 | -174.46 EUR | 16/226 | -10.91 EUR |
| trailing pegado (3%) | -1.16% | 169 | -195.61 EUR | 20/169 | -10.00 EUR |
| escalera + stop vol x2.5 | -1.59% | 257 | -408.25 EUR | 14/257 | -10.63 EUR |
| escalera + stop vol x3 | -1.68% | 252 | -422.54 EUR | 14/252 | -12.76 EUR |
| LA REAL (escalera 25/08) | -2.24% | 437 | -980.66 EUR | 22/437 | -8.08 EUR |
| actual (8% / +5% / 5%) | -2.58% | 129 | -332.39 EUR | 15/129 | -10.00 EUR |
| arranca antes (+3%) | -2.64% | 139 | -367.34 EUR | 15/139 | -10.00 EUR |
| arranca despues (+8%) | -2.71% | 119 | -322.31 EUR | 15/119 | -10.00 EUR |
| trailing suelto (7%) | -3.14% | 117 | -367.47 EUR | 14/117 | -10.00 EUR |
| sin trailing, solo stop | -3.45% | 110 | -379.67 EUR | 12/110 | -10.00 EUR |
| stop corto (5%) | -4.63% | 267 | -1236.27 EUR | 14/267 | -7.00 EUR |

**Como leerlo:** se ordena por MEDIA por operacion, que es lo unico
comparable: cada regla cierra un numero distinto de operaciones, asi
que la que mas aguanta acumula menos total aunque sea mejor. La
columna `Ops` dice sobre cuantas se calcula cada fila. Mira tambien
`Peor`: una regla que gana mas pero con caidas grandes puede no
compensar.

## Conjunto

- Media neta: **-2.24%**
- Aciertos (>= 5 EUR limpios): 22/437 (5%)
- Resultado acumulado ficticio: -980.66 EUR sobre 437 x 100 EUR

## Analisis por factor

Cada factor se parte en tres grupos segun su valor y se compara como
acabaron. Si el grupo ALTO no va mejor que el BAJO, ese factor no
predice; si va peor, esta restando.

| Factor | Grupo | Ops | Media | Buenas | Malas |
|---|---|---|---|---|---|---|
| nota global | bajo | 145 | -1.50 EUR | 4% | 32% |
| nota global | medio | 145 | -2.81 EUR | 4% | 48% |
| nota global | alto | 147 | -2.43 EUR | 7% | 52% |
| puesto en el ranking | bajo | 145 | -2.27 EUR | 6% | 48% |
| puesto en el ranking | medio | 145 | -2.35 EUR | 6% | 46% |
| puesto en el ranking | alto | 147 | -2.12 EUR | 4% | 39% |
| potencial hasta objetivo | bajo | 145 | -2.48 EUR | 5% | 44% |
| potencial hasta objetivo | medio | 145 | -2.52 EUR | 3% | 46% |
| potencial hasta objetivo | alto | 147 | -1.75 EUR | 7% | 43% |
| dispersion | bajo | 145 | -2.11 EUR | 6% | 47% |
| dispersion | medio | 145 | -2.75 EUR | 3% | 46% |
| dispersion | alto | 147 | -1.88 EUR | 5% | 40% |
| % compra fuerte | bajo | 137 | -2.39 EUR | 4% | 43% |
| % compra fuerte | medio | 137 | -1.91 EUR | 7% | 44% |
| % compra fuerte | alto | 138 | -2.43 EUR | 4% | 44% |
| momentum 30d | bajo | 145 | -2.05 EUR | 6% | 44% |
| momentum 30d | medio | 145 | -2.28 EUR | 7% | 46% |
| momentum 30d | alto | 147 | -2.40 EUR | 2% | 44% |
| fuerza relativa | bajo | 145 | -2.58 EUR | 6% | 51% |
| fuerza relativa | medio | 145 | -2.05 EUR | 6% | 43% |
| fuerza relativa | alto | 147 | -2.11 EUR | 3% | 39% |
| RSI | bajo | 145 | -2.14 EUR | 6% | 46% |
| RSI | medio | 145 | -2.53 EUR | 6% | 48% |
| RSI | alto | 147 | -2.07 EUR | 3% | 39% |
| volumen relativo | bajo | 140 | -1.79 EUR | 9% | 44% |
| volumen relativo | medio | 140 | -2.15 EUR | 3% | 41% |
| volumen relativo | alto | 140 | -2.69 EUR | 4% | 45% |
| volatilidad | bajo | 140 | -1.60 EUR | 6% | 36% |
| volatilidad | medio | 140 | -2.15 EUR | 6% | 43% |
| volatilidad | alto | 140 | -2.88 EUR | 3% | 50% |
| liquidez | bajo | 140 | -2.33 EUR | 6% | 46% |
| liquidez | medio | 140 | -2.04 EUR | 4% | 41% |
| liquidez | alto | 140 | -2.26 EUR | 5% | 42% |
| distancia max 52s | bajo | 140 | -1.83 EUR | 6% | 41% |
| distancia max 52s | medio | 140 | -1.98 EUR | 5% | 42% |
| distancia max 52s | alto | 140 | -2.82 EUR | 4% | 46% |
| consenso | buy | 312 | -2.25 EUR | 5% | 43% |
| consenso | strong_buy | 125 | -2.24 EUR | 6% | 48% |
| tendencia tecnica | alcista | 218 | -2.52 EUR | 5% | 45% |
| tendencia tecnica | mixta | 124 | -2.48 EUR | 4% | 48% |
| tendencia tecnica | bajista | 95 | -1.32 EUR | 7% | 38% |
| tendencia analistas | mejorando | 196 | -2.28 EUR | 5% | 45% |
| tendencia analistas | estable | 149 | -2.57 EUR | 6% | 48% |
| tendencia analistas | empeorando | 18 | -2.35 EUR | 6% | 50% |
| regimen de mercado | neutro | 185 | -2.05 EUR | 8% | 44% |
| regimen de mercado | adverso | 137 | -1.56 EUR | 3% | 32% |
| regimen de mercado | favorable | 115 | -3.36 EUR | 3% | 59% |
| catalizador | con catalizador | 17 | -1.74 EUR | 6% | 35% |
| catalizador | sin catalizador | 420 | -2.26 EUR | 5% | 45% |

### Que factor separa mas

Diferencia entre el grupo alto y el bajo. Positivo = mas valor
es mejor. Negativo = el factor esta al reves y penaliza acertar.

| Factor | Bajo | Alto | Diferencia |
|---|---|---|---|
| potencial hasta objetivo | -2.48 | -1.75 | **+0.73 EUR** |
| fuerza relativa | -2.58 | -2.11 | **+0.47 EUR** |
| dispersion | -2.11 | -1.88 | **+0.24 EUR** |
| puesto en el ranking | -2.27 | -2.12 | **+0.15 EUR** |
| liquidez | -2.33 | -2.26 | **+0.07 EUR** |
| RSI | -2.14 | -2.07 | **+0.07 EUR** |
| % compra fuerte | -2.39 | -2.43 | **-0.04 EUR** |
| momentum 30d | -2.05 | -2.40 | **-0.35 EUR** |
| volumen relativo | -1.79 | -2.69 | **-0.90 EUR** |
| nota global | -1.50 | -2.43 | **-0.93 EUR** |
| distancia max 52s | -1.83 | -2.82 | **-1.00 EUR** |
| volatilidad | -1.60 | -2.88 | **-1.28 EUR** |

Los de arriba merecen MAS peso; los de abajo, menos o al reves.
