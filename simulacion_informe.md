# Simulacion en paralelo

Actualizado: 2026-12-08 07:09 · dia 107 de ejecucion
**Revision nº7 disponible.** Pega este informe en el chat para decidir la ponderacion.

- Operaciones cerradas: **435**
- Operaciones abiertas: 69

## Como acabaron

| Estado | Ops | % del total | Media |
|---|---|---|---|
| top | 4 | 1% | +16.71 EUR |
| beneficio | 18 | 4% | +8.53 EUR |
| flojo | 197 | 45% | +1.36 EUR |
| plano | 23 | 5% | -1.73 EUR |
| perdida | 105 | 24% | -7.31 EUR |
| nefasta | 88 | 20% | -7.46 EUR |

## Por tramo del ranking

| Franja | Ops | Media neta | Con 5 EUR+ | Llegaron al suelo | Sesiones |
|---|---|---|---|---|---|---|
| 1-10 | 84 | -2.04% | 5/84 (6%) | 16/84 | 9 |
| 11-20 | 112 | -2.19% | 8/112 (7%) | 20/112 | 9 |
| 21-30 | 239 | -2.34% | 9/239 (4%) | 39/239 | 9 |

## Contra el indice

Lo unico que dice si la seleccion vale. Perder un 2% con el indice
cayendo un 4% es GANARLE al mercado; perderlo con el indice subiendo
un 3% es un desastre. El numero suelto no significa nada.

| Franja | Ops | Operacion | Indice | Diferencia | Ganan al indice |
|---|---|---|---|---|---|
| 1-10 | 39 | -1.44% | -0.39% | **-1.05%** | 13/39 (33%) |
| 11-20 | 62 | -1.01% | -0.58% | **-0.43%** | 33/62 (53%) |
| 21-30 | 147 | -0.91% | -0.26% | **-0.65%** | 71/147 (48%) |

**En conjunto:** -1.02% de media frente a -0.36% del indice, una diferencia de **-0.66%**. 117 de 248 operaciones (47%) batieron a su indice.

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
| escalera + stop vol x2.5 | -1.59% | 255 | -405.04 EUR | 14/255 | -10.63 EUR |
| escalera + stop vol x3 | -1.67% | 250 | -417.98 EUR | 14/250 | -12.76 EUR |
| LA REAL (escalera 25/08) | -2.24% | 435 | -976.11 EUR | 22/435 | -8.08 EUR |
| actual (8% / +5% / 5%) | -2.58% | 129 | -332.39 EUR | 15/129 | -10.00 EUR |
| arranca antes (+3%) | -2.64% | 139 | -367.34 EUR | 15/139 | -10.00 EUR |
| arranca despues (+8%) | -2.71% | 119 | -322.31 EUR | 15/119 | -10.00 EUR |
| trailing suelto (7%) | -3.14% | 117 | -367.47 EUR | 14/117 | -10.00 EUR |
| sin trailing, solo stop | -3.45% | 110 | -379.67 EUR | 12/110 | -10.00 EUR |
| stop corto (5%) | -4.62% | 266 | -1229.27 EUR | 14/266 | -7.00 EUR |

**Como leerlo:** se ordena por MEDIA por operacion, que es lo unico
comparable: cada regla cierra un numero distinto de operaciones, asi
que la que mas aguanta acumula menos total aunque sea mejor. La
columna `Ops` dice sobre cuantas se calcula cada fila. Mira tambien
`Peor`: una regla que gana mas pero con caidas grandes puede no
compensar.

## Conjunto

- Media neta: **-2.24%**
- Aciertos (>= 5 EUR limpios): 22/435 (5%)
- Resultado acumulado ficticio: -976.11 EUR sobre 435 x 100 EUR

## Analisis por factor

Cada factor se parte en tres grupos segun su valor y se compara como
acabaron. Si el grupo ALTO no va mejor que el BAJO, ese factor no
predice; si va peor, esta restando.

| Factor | Grupo | Ops | Media | Buenas | Malas |
|---|---|---|---|---|---|---|
| nota global | bajo | 145 | -1.50 EUR | 4% | 32% |
| nota global | medio | 145 | -2.89 EUR | 4% | 49% |
| nota global | alto | 145 | -2.35 EUR | 7% | 52% |
| puesto en el ranking | bajo | 145 | -2.13 EUR | 6% | 48% |
| puesto en el ranking | medio | 145 | -2.51 EUR | 5% | 46% |
| puesto en el ranking | alto | 145 | -2.10 EUR | 4% | 39% |
| potencial hasta objetivo | bajo | 145 | -2.41 EUR | 5% | 43% |
| potencial hasta objetivo | medio | 145 | -2.58 EUR | 3% | 47% |
| potencial hasta objetivo | alto | 145 | -1.74 EUR | 7% | 43% |
| dispersion | bajo | 145 | -2.13 EUR | 6% | 47% |
| dispersion | medio | 145 | -2.66 EUR | 3% | 46% |
| dispersion | alto | 145 | -1.93 EUR | 6% | 41% |
| % compra fuerte | bajo | 137 | -2.39 EUR | 4% | 43% |
| % compra fuerte | medio | 137 | -1.85 EUR | 7% | 43% |
| % compra fuerte | alto | 137 | -2.46 EUR | 4% | 45% |
| momentum 30d | bajo | 145 | -2.13 EUR | 6% | 45% |
| momentum 30d | medio | 145 | -2.28 EUR | 7% | 46% |
| momentum 30d | alto | 145 | -2.32 EUR | 2% | 43% |
| fuerza relativa | bajo | 145 | -2.58 EUR | 6% | 51% |
| fuerza relativa | medio | 145 | -2.06 EUR | 6% | 43% |
| fuerza relativa | alto | 145 | -2.09 EUR | 3% | 39% |
| RSI | bajo | 145 | -2.22 EUR | 6% | 47% |
| RSI | medio | 145 | -2.53 EUR | 6% | 48% |
| RSI | alto | 145 | -1.99 EUR | 3% | 38% |
| volumen relativo | bajo | 139 | -1.83 EUR | 9% | 44% |
| volumen relativo | medio | 139 | -2.18 EUR | 3% | 41% |
| volumen relativo | alto | 140 | -2.63 EUR | 4% | 44% |
| volatilidad | bajo | 139 | -1.61 EUR | 6% | 37% |
| volatilidad | medio | 139 | -2.09 EUR | 6% | 42% |
| volatilidad | alto | 140 | -2.93 EUR | 3% | 51% |
| liquidez | bajo | 139 | -2.37 EUR | 6% | 46% |
| liquidez | medio | 139 | -2.06 EUR | 4% | 41% |
| liquidez | alto | 140 | -2.20 EUR | 5% | 42% |
| distancia max 52s | bajo | 139 | -1.86 EUR | 6% | 41% |
| distancia max 52s | medio | 139 | -2.00 EUR | 5% | 42% |
| distancia max 52s | alto | 140 | -2.76 EUR | 4% | 46% |
| consenso | buy | 311 | -2.23 EUR | 5% | 43% |
| consenso | strong_buy | 124 | -2.29 EUR | 6% | 48% |
| tendencia tecnica | alcista | 217 | -2.49 EUR | 5% | 45% |
| tendencia tecnica | mixta | 124 | -2.48 EUR | 4% | 48% |
| tendencia tecnica | bajista | 94 | -1.37 EUR | 7% | 38% |
| tendencia analistas | mejorando | 194 | -2.28 EUR | 5% | 45% |
| tendencia analistas | estable | 149 | -2.57 EUR | 6% | 48% |
| tendencia analistas | empeorando | 18 | -2.35 EUR | 6% | 50% |
| regimen de mercado | neutro | 184 | -2.02 EUR | 8% | 44% |
| regimen de mercado | adverso | 136 | -1.60 EUR | 3% | 32% |
| regimen de mercado | favorable | 115 | -3.36 EUR | 3% | 59% |
| catalizador | con catalizador | 17 | -1.74 EUR | 6% | 35% |
| catalizador | sin catalizador | 418 | -2.26 EUR | 5% | 45% |

### Que factor separa mas

Diferencia entre el grupo alto y el bajo. Positivo = mas valor
es mejor. Negativo = el factor esta al reves y penaliza acertar.

| Factor | Bajo | Alto | Diferencia |
|---|---|---|---|
| potencial hasta objetivo | -2.41 | -1.74 | **+0.68 EUR** |
| fuerza relativa | -2.58 | -2.09 | **+0.49 EUR** |
| RSI | -2.22 | -1.99 | **+0.23 EUR** |
| dispersion | -2.13 | -1.93 | **+0.20 EUR** |
| liquidez | -2.37 | -2.20 | **+0.18 EUR** |
| puesto en el ranking | -2.13 | -2.10 | **+0.03 EUR** |
| % compra fuerte | -2.39 | -2.46 | **-0.07 EUR** |
| momentum 30d | -2.13 | -2.32 | **-0.19 EUR** |
| volumen relativo | -1.83 | -2.63 | **-0.80 EUR** |
| nota global | -1.50 | -2.35 | **-0.85 EUR** |
| distancia max 52s | -1.86 | -2.76 | **-0.89 EUR** |
| volatilidad | -1.61 | -2.93 | **-1.32 EUR** |

Los de arriba merecen MAS peso; los de abajo, menos o al reves.
