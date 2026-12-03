# Simulacion en paralelo

Actualizado: 2026-12-03 15:52 · dia 102 de ejecucion
Proxima revision de ponderacion en 3 dias.

- Operaciones cerradas: **421**
- Operaciones abiertas: 66

## Como acabaron

| Estado | Ops | % del total | Media |
|---|---|---|---|
| top | 4 | 1% | +16.71 EUR |
| beneficio | 18 | 4% | +8.53 EUR |
| flojo | 185 | 44% | +1.33 EUR |
| plano | 22 | 5% | -1.74 EUR |
| perdida | 105 | 25% | -7.31 EUR |
| nefasta | 87 | 21% | -7.45 EUR |

## Por tramo del ranking

| Franja | Ops | Media neta | Con 5 EUR+ | Llegaron al suelo | Sesiones |
|---|---|---|---|---|---|---|
| 1-10 | 82 | -2.11% | 5/82 (6%) | 16/82 | 9 |
| 11-20 | 107 | -2.39% | 8/107 (7%) | 17/107 | 9 |
| 21-30 | 232 | -2.41% | 9/232 (4%) | 37/232 | 9 |

## Contra el indice

Lo unico que dice si la seleccion vale. Perder un 2% con el indice
cayendo un 4% es GANARLE al mercado; perderlo con el indice subiendo
un 3% es un desastre. El numero suelto no significa nada.

| Franja | Ops | Operacion | Indice | Diferencia | Ganan al indice |
|---|---|---|---|---|---|
| 1-10 | 37 | -1.57% | -0.68% | **-0.90%** | 13/37 (35%) |
| 11-20 | 57 | -1.28% | -0.73% | **-0.55%** | 30/57 (53%) |
| 21-30 | 141 | -1.00% | -0.28% | **-0.72%** | 67/141 (48%) |

**En conjunto:** -1.16% de media frente a -0.45% del indice, una diferencia de **-0.70%**. 110 de 235 operaciones (47%) batieron a su indice.

La seleccion NO esta aportando: habria salido mejor comprar el
indice. Aqui si toca revisar la ponderacion del scoring.


**Como leerlo:** si la fila `top` no supera claramente a `media` y
`cola`, el score NO esta ordenando bien y hay que revisar los pesos.

## Por motivo de salida

- **plazo maximo**: 65 operaciones, media -0.35%

## Comparacion de reglas de salida

Todas sobre las MISMAS operaciones y los mismos dias.

| Regla | Media | Ops | Total | Aciertos | Peor |
|---|---|---|---|---|---|
| escalera + stop vol x4 | -0.87% | 212 | -184.97 EUR | 16/212 | -10.91 EUR |
| trailing pegado (3%) | -1.34% | 160 | -214.89 EUR | 20/160 | -10.00 EUR |
| escalera + stop vol x2.5 | -1.58% | 242 | -383.23 EUR | 14/242 | -10.63 EUR |
| escalera + stop vol x3 | -1.69% | 237 | -401.61 EUR | 14/237 | -12.76 EUR |
| LA REAL (escalera 25/08) | -2.35% | 421 | -987.63 EUR | 22/421 | -8.08 EUR |
| actual (8% / +5% / 5%) | -2.76% | 123 | -339.87 EUR | 15/123 | -10.00 EUR |
| arranca antes (+3%) | -2.82% | 133 | -374.82 EUR | 15/133 | -10.00 EUR |
| arranca despues (+8%) | -2.92% | 113 | -329.79 EUR | 15/113 | -10.00 EUR |
| trailing suelto (7%) | -3.34% | 112 | -373.99 EUR | 14/112 | -10.00 EUR |
| sin trailing, solo stop | -3.68% | 105 | -386.19 EUR | 12/105 | -10.00 EUR |
| stop corto (5%) | -4.72% | 256 | -1208.75 EUR | 14/256 | -7.00 EUR |

**Como leerlo:** se ordena por MEDIA por operacion, que es lo unico
comparable: cada regla cierra un numero distinto de operaciones, asi
que la que mas aguanta acumula menos total aunque sea mejor. La
columna `Ops` dice sobre cuantas se calcula cada fila. Mira tambien
`Peor`: una regla que gana mas pero con caidas grandes puede no
compensar.

## Conjunto

- Media neta: **-2.35%**
- Aciertos (>= 5 EUR limpios): 22/421 (5%)
- Resultado acumulado ficticio: -987.63 EUR sobre 421 x 100 EUR

## Analisis por factor

Cada factor se parte en tres grupos segun su valor y se compara como
acabaron. Si el grupo ALTO no va mejor que el BAJO, ese factor no
predice; si va peor, esta restando.

| Factor | Grupo | Ops | Media | Buenas | Malas |
|---|---|---|---|---|---|---|
| nota global | bajo | 140 | -1.58 EUR | 4% | 34% |
| nota global | medio | 140 | -3.04 EUR | 4% | 51% |
| nota global | alto | 141 | -2.42 EUR | 7% | 52% |
| puesto en el ranking | bajo | 140 | -2.28 EUR | 6% | 49% |
| puesto en el ranking | medio | 140 | -2.49 EUR | 6% | 48% |
| puesto en el ranking | alto | 141 | -2.27 EUR | 4% | 40% |
| potencial hasta objetivo | bajo | 140 | -2.55 EUR | 5% | 45% |
| potencial hasta objetivo | medio | 140 | -2.71 EUR | 4% | 49% |
| potencial hasta objetivo | alto | 141 | -1.79 EUR | 7% | 43% |
| dispersion | bajo | 140 | -2.26 EUR | 6% | 49% |
| dispersion | medio | 140 | -2.75 EUR | 4% | 46% |
| dispersion | alto | 141 | -2.03 EUR | 6% | 42% |
| % compra fuerte | bajo | 132 | -2.46 EUR | 4% | 44% |
| % compra fuerte | medio | 132 | -2.02 EUR | 7% | 45% |
| % compra fuerte | alto | 133 | -2.53 EUR | 5% | 45% |
| momentum 30d | bajo | 140 | -2.14 EUR | 6% | 45% |
| momentum 30d | medio | 140 | -2.34 EUR | 6% | 46% |
| momentum 30d | alto | 141 | -2.56 EUR | 3% | 46% |
| fuerza relativa | bajo | 140 | -2.62 EUR | 6% | 51% |
| fuerza relativa | medio | 140 | -2.30 EUR | 6% | 45% |
| fuerza relativa | alto | 141 | -2.12 EUR | 4% | 40% |
| RSI | bajo | 140 | -2.19 EUR | 6% | 46% |
| RSI | medio | 140 | -2.57 EUR | 6% | 49% |
| RSI | alto | 141 | -2.28 EUR | 3% | 41% |
| volumen relativo | bajo | 134 | -1.95 EUR | 9% | 46% |
| volumen relativo | medio | 134 | -2.31 EUR | 3% | 43% |
| volumen relativo | alto | 136 | -2.68 EUR | 4% | 45% |
| volatilidad | bajo | 134 | -1.60 EUR | 7% | 37% |
| volatilidad | medio | 134 | -2.25 EUR | 6% | 44% |
| volatilidad | alto | 136 | -3.08 EUR | 3% | 52% |
| liquidez | bajo | 134 | -2.49 EUR | 5% | 47% |
| liquidez | medio | 134 | -2.13 EUR | 5% | 43% |
| liquidez | alto | 136 | -2.32 EUR | 5% | 43% |
| distancia max 52s | bajo | 134 | -1.84 EUR | 6% | 41% |
| distancia max 52s | medio | 134 | -2.22 EUR | 5% | 45% |
| distancia max 52s | alto | 136 | -2.88 EUR | 4% | 47% |
| consenso | buy | 301 | -2.35 EUR | 5% | 44% |
| consenso | strong_buy | 120 | -2.34 EUR | 6% | 49% |
| tendencia tecnica | alcista | 208 | -2.65 EUR | 5% | 47% |
| tendencia tecnica | mixta | 120 | -2.56 EUR | 4% | 48% |
| tendencia tecnica | bajista | 93 | -1.39 EUR | 8% | 39% |
| tendencia analistas | mejorando | 188 | -2.36 EUR | 5% | 46% |
| tendencia analistas | estable | 142 | -2.76 EUR | 6% | 51% |
| tendencia analistas | empeorando | 18 | -2.35 EUR | 6% | 50% |
| regimen de mercado | neutro | 183 | -2.04 EUR | 8% | 44% |
| regimen de mercado | adverso | 123 | -1.86 EUR | 3% | 35% |
| regimen de mercado | favorable | 115 | -3.36 EUR | 3% | 59% |
| catalizador | con catalizador | 16 | -1.90 EUR | 6% | 38% |
| catalizador | sin catalizador | 405 | -2.36 EUR | 5% | 46% |

### Que factor separa mas

Diferencia entre el grupo alto y el bajo. Positivo = mas valor
es mejor. Negativo = el factor esta al reves y penaliza acertar.

| Factor | Bajo | Alto | Diferencia |
|---|---|---|---|
| potencial hasta objetivo | -2.55 | -1.79 | **+0.76 EUR** |
| fuerza relativa | -2.62 | -2.12 | **+0.50 EUR** |
| dispersion | -2.26 | -2.03 | **+0.23 EUR** |
| liquidez | -2.49 | -2.32 | **+0.17 EUR** |
| puesto en el ranking | -2.28 | -2.27 | **+0.01 EUR** |
| % compra fuerte | -2.46 | -2.53 | **-0.06 EUR** |
| RSI | -2.19 | -2.28 | **-0.09 EUR** |
| momentum 30d | -2.14 | -2.56 | **-0.42 EUR** |
| volumen relativo | -1.95 | -2.68 | **-0.73 EUR** |
| nota global | -1.58 | -2.42 | **-0.84 EUR** |
| distancia max 52s | -1.84 | -2.88 | **-1.04 EUR** |
| volatilidad | -1.60 | -3.08 | **-1.48 EUR** |

Los de arriba merecen MAS peso; los de abajo, menos o al reves.
