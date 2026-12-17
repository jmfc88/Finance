# Simulacion en paralelo

Actualizado: 2026-12-17 15:50 · dia 116 de ejecucion
Proxima revision de ponderacion en 4 dias.

- Operaciones cerradas: **490**
- Operaciones abiertas: 56

## Como acabaron

| Estado | Ops | % del total | Media |
|---|---|---|---|
| top | 6 | 1% | +17.71 EUR |
| beneficio | 26 | 5% | +8.67 EUR |
| flojo | 217 | 44% | +1.37 EUR |
| plano | 26 | 5% | -1.72 EUR |
| perdida | 123 | 25% | -7.26 EUR |
| nefasta | 92 | 19% | -7.49 EUR |

## Por tramo del ranking

| Franja | Ops | Media neta | Con 5 EUR+ | Llegaron al suelo | Sesiones |
|---|---|---|---|---|---|---|
| 1-10 | 94 | -2.19% | 5/94 (5%) | 18/94 | 9 |
| 11-20 | 122 | -2.25% | 9/122 (7%) | 22/122 | 9 |
| 21-30 | 274 | -1.89% | 18/274 (7%) | 54/274 | 9 |

## Contra el indice

Lo unico que dice si la seleccion vale. Perder un 2% con el indice
cayendo un 4% es GANARLE al mercado; perderlo con el indice subiendo
un 3% es un desastre. El numero suelto no significa nada.

| Franja | Ops | Operacion | Indice | Diferencia | Ganan al indice |
|---|---|---|---|---|---|
| 1-10 | 49 | -1.86% | -0.55% | **-1.31%** | 17/49 (35%) |
| 11-20 | 72 | -1.28% | -0.70% | **-0.58%** | 36/72 (50%) |
| 21-30 | 182 | -0.51% | -0.76% | **+0.26%** | 96/182 (53%) |

**En conjunto:** -0.91% de media frente a -0.71% del indice, una diferencia de **-0.19%**. 149 de 303 operaciones (49%) batieron a su indice.

La seleccion NO esta aportando: habria salido mejor comprar el
indice. Aqui si toca revisar la ponderacion del scoring.


**Como leerlo:** si la fila `top` no supera claramente a `media` y
`cola`, el score NO esta ordenando bien y hay que revisar los pesos.

## Por motivo de salida

- **plazo maximo**: 84 operaciones, media +0.29%

## Comparacion de reglas de salida

Todas sobre las MISMAS operaciones y los mismos dias.

| Regla | Media | Ops | Total | Aciertos | Peor |
|---|---|---|---|---|---|
| trailing pegado (3%) | -0.58% | 195 | -113.93 EUR | 28/195 | -10.00 EUR |
| escalera + stop vol x4 | -0.59% | 273 | -160.24 EUR | 25/273 | -10.91 EUR |
| escalera + stop vol x2.5 | -1.57% | 310 | -487.56 EUR | 18/310 | -10.63 EUR |
| escalera + stop vol x3 | -1.61% | 305 | -492.57 EUR | 20/305 | -12.76 EUR |
| actual (8% / +5% / 5%) | -1.85% | 148 | -273.63 EUR | 21/148 | -10.00 EUR |
| arranca despues (+8%) | -1.92% | 136 | -261.71 EUR | 21/136 | -10.00 EUR |
| arranca antes (+3%) | -1.96% | 159 | -312.39 EUR | 21/159 | -10.00 EUR |
| LA REAL (escalera 25/08) | -2.04% | 490 | -998.39 EUR | 32/490 | -8.08 EUR |
| trailing suelto (7%) | -2.44% | 132 | -322.30 EUR | 19/132 | -10.00 EUR |
| sin trailing, solo stop | -2.74% | 124 | -339.67 EUR | 16/124 | -10.00 EUR |
| stop corto (5%) | -4.42% | 303 | -1338.73 EUR | 18/303 | -7.00 EUR |

**Como leerlo:** se ordena por MEDIA por operacion, que es lo unico
comparable: cada regla cierra un numero distinto de operaciones, asi
que la que mas aguanta acumula menos total aunque sea mejor. La
columna `Ops` dice sobre cuantas se calcula cada fila. Mira tambien
`Peor`: una regla que gana mas pero con caidas grandes puede no
compensar.

## Conjunto

- Media neta: **-2.04%**
- Aciertos (>= 5 EUR limpios): 32/490 (7%)
- Resultado acumulado ficticio: -998.39 EUR sobre 490 x 100 EUR

## Analisis por factor

Cada factor se parte en tres grupos segun su valor y se compara como
acabaron. Si el grupo ALTO no va mejor que el BAJO, ese factor no
predice; si va peor, esta restando.

| Factor | Grupo | Ops | Media | Buenas | Malas |
|---|---|---|---|---|---|---|
| nota global | bajo | 163 | -1.40 EUR | 7% | 34% |
| nota global | medio | 163 | -2.26 EUR | 7% | 46% |
| nota global | alto | 164 | -2.46 EUR | 6% | 52% |
| puesto en el ranking | bajo | 163 | -2.30 EUR | 6% | 50% |
| puesto en el ranking | medio | 163 | -1.98 EUR | 7% | 44% |
| puesto en el ranking | alto | 164 | -1.83 EUR | 6% | 38% |
| potencial hasta objetivo | bajo | 163 | -2.40 EUR | 6% | 44% |
| potencial hasta objetivo | medio | 163 | -2.49 EUR | 4% | 48% |
| potencial hasta objetivo | alto | 164 | -1.23 EUR | 10% | 40% |
| dispersion | bajo | 163 | -2.19 EUR | 7% | 48% |
| dispersion | medio | 163 | -2.02 EUR | 7% | 44% |
| dispersion | alto | 164 | -1.91 EUR | 6% | 40% |
| % compra fuerte | bajo | 154 | -1.84 EUR | 6% | 41% |
| % compra fuerte | medio | 154 | -1.93 EUR | 8% | 45% |
| % compra fuerte | alto | 156 | -2.33 EUR | 5% | 44% |
| momentum 30d | bajo | 163 | -1.98 EUR | 7% | 44% |
| momentum 30d | medio | 163 | -2.10 EUR | 9% | 45% |
| momentum 30d | alto | 164 | -2.03 EUR | 4% | 42% |
| fuerza relativa | bajo | 163 | -2.48 EUR | 6% | 50% |
| fuerza relativa | medio | 163 | -1.91 EUR | 9% | 43% |
| fuerza relativa | alto | 164 | -1.73 EUR | 4% | 38% |
| RSI | bajo | 163 | -1.98 EUR | 7% | 46% |
| RSI | medio | 163 | -2.06 EUR | 9% | 47% |
| RSI | alto | 164 | -2.07 EUR | 3% | 39% |
| volumen relativo | bajo | 157 | -1.54 EUR | 11% | 43% |
| volumen relativo | medio | 157 | -2.29 EUR | 3% | 43% |
| volumen relativo | alto | 159 | -2.16 EUR | 6% | 43% |
| volatilidad | bajo | 157 | -1.40 EUR | 7% | 36% |
| volatilidad | medio | 157 | -2.37 EUR | 6% | 45% |
| volatilidad | alto | 159 | -2.23 EUR | 6% | 47% |
| liquidez | bajo | 157 | -2.35 EUR | 6% | 46% |
| liquidez | medio | 157 | -1.39 EUR | 8% | 39% |
| liquidez | alto | 159 | -2.26 EUR | 6% | 43% |
| distancia max 52s | bajo | 157 | -1.39 EUR | 9% | 41% |
| distancia max 52s | medio | 157 | -1.94 EUR | 6% | 42% |
| distancia max 52s | alto | 159 | -2.66 EUR | 5% | 45% |
| consenso | buy | 350 | -2.22 EUR | 6% | 43% |
| consenso | strong_buy | 140 | -1.59 EUR | 8% | 45% |
| tendencia tecnica | alcista | 248 | -2.31 EUR | 6% | 44% |
| tendencia tecnica | mixta | 137 | -2.20 EUR | 6% | 47% |
| tendencia tecnica | bajista | 105 | -1.19 EUR | 10% | 39% |
| tendencia analistas | mejorando | 217 | -2.01 EUR | 7% | 44% |
| tendencia analistas | estable | 170 | -2.58 EUR | 6% | 49% |
| tendencia analistas | empeorando | 19 | -1.66 EUR | 11% | 47% |
| regimen de mercado | neutro | 204 | -2.02 EUR | 8% | 44% |
| regimen de mercado | adverso | 171 | -1.17 EUR | 7% | 33% |
| regimen de mercado | favorable | 115 | -3.36 EUR | 3% | 59% |
| catalizador | con catalizador | 17 | -1.74 EUR | 6% | 35% |
| catalizador | sin catalizador | 473 | -2.05 EUR | 7% | 44% |

### Que factor separa mas

Diferencia entre el grupo alto y el bajo. Positivo = mas valor
es mejor. Negativo = el factor esta al reves y penaliza acertar.

| Factor | Bajo | Alto | Diferencia |
|---|---|---|---|
| potencial hasta objetivo | -2.40 | -1.23 | **+1.17 EUR** |
| fuerza relativa | -2.48 | -1.73 | **+0.75 EUR** |
| puesto en el ranking | -2.30 | -1.83 | **+0.46 EUR** |
| dispersion | -2.19 | -1.91 | **+0.28 EUR** |
| liquidez | -2.35 | -2.26 | **+0.09 EUR** |
| momentum 30d | -1.98 | -2.03 | **-0.05 EUR** |
| RSI | -1.98 | -2.07 | **-0.09 EUR** |
| % compra fuerte | -1.84 | -2.33 | **-0.49 EUR** |
| volumen relativo | -1.54 | -2.16 | **-0.62 EUR** |
| volatilidad | -1.40 | -2.23 | **-0.84 EUR** |
| nota global | -1.40 | -2.46 | **-1.06 EUR** |
| distancia max 52s | -1.39 | -2.66 | **-1.27 EUR** |

Los de arriba merecen MAS peso; los de abajo, menos o al reves.
