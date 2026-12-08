# Simulacion en paralelo

Actualizado: 2026-12-08 11:51 · dia 107 de ejecucion
**Revision nº7 disponible.** Pega este informe en el chat para decidir la ponderacion.

- Operaciones cerradas: **436**
- Operaciones abiertas: 68

## Como acabaron

| Estado | Ops | % del total | Media |
|---|---|---|---|
| top | 4 | 1% | +16.71 EUR |
| beneficio | 18 | 4% | +8.53 EUR |
| flojo | 197 | 45% | +1.36 EUR |
| plano | 23 | 5% | -1.73 EUR |
| perdida | 105 | 24% | -7.31 EUR |
| nefasta | 89 | 20% | -7.47 EUR |

## Por tramo del ranking

| Franja | Ops | Media neta | Con 5 EUR+ | Llegaron al suelo | Sesiones |
|---|---|---|---|---|---|---|
| 1-10 | 85 | -2.11% | 5/85 (6%) | 16/85 | 9 |
| 11-20 | 112 | -2.19% | 8/112 (7%) | 20/112 | 9 |
| 21-30 | 239 | -2.34% | 9/239 (4%) | 39/239 | 9 |

## Contra el indice

Lo unico que dice si la seleccion vale. Perder un 2% con el indice
cayendo un 4% es GANARLE al mercado; perderlo con el indice subiendo
un 3% es un desastre. El numero suelto no significa nada.

| Franja | Ops | Operacion | Indice | Diferencia | Ganan al indice |
|---|---|---|---|---|---|
| 1-10 | 40 | -1.60% | -0.37% | **-1.23%** | 13/40 (32%) |
| 11-20 | 62 | -1.01% | -0.58% | **-0.43%** | 33/62 (53%) |
| 21-30 | 147 | -0.91% | -0.26% | **-0.65%** | 71/147 (48%) |

**En conjunto:** -1.05% de media frente a -0.36% del indice, una diferencia de **-0.69%**. 117 de 249 operaciones (47%) batieron a su indice.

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
| escalera + stop vol x4 | -0.79% | 225 | -177.99 EUR | 16/225 | -10.91 EUR |
| trailing pegado (3%) | -1.19% | 168 | -199.51 EUR | 20/168 | -10.00 EUR |
| escalera + stop vol x2.5 | -1.61% | 256 | -411.78 EUR | 14/256 | -10.63 EUR |
| escalera + stop vol x3 | -1.70% | 251 | -426.07 EUR | 14/251 | -12.76 EUR |
| LA REAL (escalera 25/08) | -2.26% | 436 | -984.19 EUR | 22/436 | -8.08 EUR |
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

- Media neta: **-2.26%**
- Aciertos (>= 5 EUR limpios): 22/436 (5%)
- Resultado acumulado ficticio: -984.19 EUR sobre 436 x 100 EUR

## Analisis por factor

Cada factor se parte en tres grupos segun su valor y se compara como
acabaron. Si el grupo ALTO no va mejor que el BAJO, ese factor no
predice; si va peor, esta restando.

| Factor | Grupo | Ops | Media | Buenas | Malas |
|---|---|---|---|---|---|---|
| nota global | bajo | 145 | -1.50 EUR | 4% | 32% |
| nota global | medio | 145 | -2.89 EUR | 4% | 49% |
| nota global | alto | 146 | -2.39 EUR | 7% | 52% |
| puesto en el ranking | bajo | 145 | -2.27 EUR | 6% | 48% |
| puesto en el ranking | medio | 145 | -2.43 EUR | 6% | 46% |
| puesto en el ranking | alto | 146 | -2.08 EUR | 4% | 39% |
| potencial hasta objetivo | bajo | 145 | -2.48 EUR | 5% | 44% |
| potencial hasta objetivo | medio | 145 | -2.52 EUR | 3% | 46% |
| potencial hasta objetivo | alto | 146 | -1.78 EUR | 7% | 43% |
| dispersion | bajo | 145 | -2.13 EUR | 6% | 47% |
| dispersion | medio | 145 | -2.73 EUR | 3% | 46% |
| dispersion | alto | 146 | -1.91 EUR | 5% | 40% |
| % compra fuerte | bajo | 137 | -2.39 EUR | 4% | 43% |
| % compra fuerte | medio | 137 | -1.91 EUR | 7% | 44% |
| % compra fuerte | alto | 138 | -2.43 EUR | 4% | 44% |
| momentum 30d | bajo | 145 | -2.13 EUR | 6% | 45% |
| momentum 30d | medio | 145 | -2.28 EUR | 7% | 46% |
| momentum 30d | alto | 146 | -2.36 EUR | 2% | 43% |
| fuerza relativa | bajo | 145 | -2.58 EUR | 6% | 51% |
| fuerza relativa | medio | 145 | -2.06 EUR | 6% | 43% |
| fuerza relativa | alto | 146 | -2.13 EUR | 3% | 40% |
| RSI | bajo | 145 | -2.22 EUR | 6% | 47% |
| RSI | medio | 145 | -2.53 EUR | 6% | 48% |
| RSI | alto | 146 | -2.03 EUR | 3% | 38% |
| volumen relativo | bajo | 139 | -1.83 EUR | 9% | 44% |
| volumen relativo | medio | 139 | -2.18 EUR | 3% | 41% |
| volumen relativo | alto | 141 | -2.66 EUR | 4% | 45% |
| volatilidad | bajo | 139 | -1.61 EUR | 6% | 37% |
| volatilidad | medio | 139 | -2.09 EUR | 6% | 42% |
| volatilidad | alto | 141 | -2.97 EUR | 3% | 51% |
| liquidez | bajo | 139 | -2.37 EUR | 6% | 46% |
| liquidez | medio | 139 | -2.06 EUR | 4% | 41% |
| liquidez | alto | 141 | -2.24 EUR | 5% | 43% |
| distancia max 52s | bajo | 139 | -1.86 EUR | 6% | 41% |
| distancia max 52s | medio | 139 | -2.00 EUR | 5% | 42% |
| distancia max 52s | alto | 141 | -2.80 EUR | 4% | 46% |
| consenso | buy | 312 | -2.25 EUR | 5% | 43% |
| consenso | strong_buy | 124 | -2.29 EUR | 6% | 48% |
| tendencia tecnica | alcista | 218 | -2.52 EUR | 5% | 45% |
| tendencia tecnica | mixta | 124 | -2.48 EUR | 4% | 48% |
| tendencia tecnica | bajista | 94 | -1.37 EUR | 7% | 38% |
| tendencia analistas | mejorando | 195 | -2.31 EUR | 5% | 45% |
| tendencia analistas | estable | 149 | -2.57 EUR | 6% | 48% |
| tendencia analistas | empeorando | 18 | -2.35 EUR | 6% | 50% |
| regimen de mercado | neutro | 185 | -2.05 EUR | 8% | 44% |
| regimen de mercado | adverso | 136 | -1.60 EUR | 3% | 32% |
| regimen de mercado | favorable | 115 | -3.36 EUR | 3% | 59% |
| catalizador | con catalizador | 17 | -1.74 EUR | 6% | 35% |
| catalizador | sin catalizador | 419 | -2.28 EUR | 5% | 45% |

### Que factor separa mas

Diferencia entre el grupo alto y el bajo. Positivo = mas valor
es mejor. Negativo = el factor esta al reves y penaliza acertar.

| Factor | Bajo | Alto | Diferencia |
|---|---|---|---|
| potencial hasta objetivo | -2.48 | -1.78 | **+0.70 EUR** |
| fuerza relativa | -2.58 | -2.13 | **+0.44 EUR** |
| dispersion | -2.13 | -1.91 | **+0.22 EUR** |
| puesto en el ranking | -2.27 | -2.08 | **+0.19 EUR** |
| RSI | -2.22 | -2.03 | **+0.19 EUR** |
| liquidez | -2.37 | -2.24 | **+0.13 EUR** |
| % compra fuerte | -2.39 | -2.43 | **-0.04 EUR** |
| momentum 30d | -2.13 | -2.36 | **-0.23 EUR** |
| volumen relativo | -1.83 | -2.66 | **-0.84 EUR** |
| nota global | -1.50 | -2.39 | **-0.89 EUR** |
| distancia max 52s | -1.86 | -2.80 | **-0.93 EUR** |
| volatilidad | -1.61 | -2.97 | **-1.36 EUR** |

Los de arriba merecen MAS peso; los de abajo, menos o al reves.
