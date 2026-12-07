# Simulacion en paralelo

Actualizado: 2026-12-07 09:46 · dia 106 de ejecucion
**Revision nº7 disponible.** Pega este informe en el chat para decidir la ponderacion.

- Operaciones cerradas: **433**
- Operaciones abiertas: 64

## Como acabaron

| Estado | Ops | % del total | Media |
|---|---|---|---|
| top | 4 | 1% | +16.71 EUR |
| beneficio | 18 | 4% | +8.53 EUR |
| flojo | 196 | 45% | +1.36 EUR |
| plano | 23 | 5% | -1.73 EUR |
| perdida | 105 | 24% | -7.31 EUR |
| nefasta | 87 | 20% | -7.45 EUR |

## Por tramo del ranking

| Franja | Ops | Media neta | Con 5 EUR+ | Llegaron al suelo | Sesiones |
|---|---|---|---|---|---|---|
| 1-10 | 84 | -2.04% | 5/84 (6%) | 16/84 | 9 |
| 11-20 | 111 | -2.22% | 8/111 (7%) | 19/111 | 9 |
| 21-30 | 238 | -2.32% | 9/238 (4%) | 39/238 | 9 |

## Contra el indice

Lo unico que dice si la seleccion vale. Perder un 2% con el indice
cayendo un 4% es GANARLE al mercado; perderlo con el indice subiendo
un 3% es un desastre. El numero suelto no significa nada.

| Franja | Ops | Operacion | Indice | Diferencia | Ganan al indice |
|---|---|---|---|---|---|
| 1-10 | 39 | -1.44% | -0.39% | **-1.05%** | 13/39 (33%) |
| 11-20 | 61 | -1.05% | -0.66% | **-0.38%** | 33/61 (54%) |
| 21-30 | 147 | -0.91% | -0.26% | **-0.65%** | 71/147 (48%) |

**En conjunto:** -1.03% de media frente a -0.38% del indice, una diferencia de **-0.65%**. 117 de 247 operaciones (47%) batieron a su indice.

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
| escalera + stop vol x4 | -0.80% | 224 | -178.99 EUR | 16/224 | -10.91 EUR |
| trailing pegado (3%) | -1.21% | 167 | -202.64 EUR | 20/167 | -10.00 EUR |
| escalera + stop vol x2.5 | -1.60% | 254 | -406.04 EUR | 14/254 | -10.63 EUR |
| escalera + stop vol x3 | -1.68% | 249 | -418.98 EUR | 14/249 | -12.76 EUR |
| LA REAL (escalera 25/08) | -2.24% | 433 | -969.03 EUR | 22/433 | -8.08 EUR |
| actual (8% / +5% / 5%) | -2.60% | 128 | -333.35 EUR | 15/128 | -10.00 EUR |
| arranca antes (+3%) | -2.67% | 138 | -368.30 EUR | 15/138 | -10.00 EUR |
| arranca despues (+8%) | -2.74% | 118 | -323.27 EUR | 15/118 | -10.00 EUR |
| trailing suelto (7%) | -3.14% | 117 | -367.47 EUR | 14/117 | -10.00 EUR |
| sin trailing, solo stop | -3.45% | 110 | -379.67 EUR | 12/110 | -10.00 EUR |
| stop corto (5%) | -4.63% | 264 | -1223.23 EUR | 14/264 | -7.00 EUR |

**Como leerlo:** se ordena por MEDIA por operacion, que es lo unico
comparable: cada regla cierra un numero distinto de operaciones, asi
que la que mas aguanta acumula menos total aunque sea mejor. La
columna `Ops` dice sobre cuantas se calcula cada fila. Mira tambien
`Peor`: una regla que gana mas pero con caidas grandes puede no
compensar.

## Conjunto

- Media neta: **-2.24%**
- Aciertos (>= 5 EUR limpios): 22/433 (5%)
- Resultado acumulado ficticio: -969.03 EUR sobre 433 x 100 EUR

## Analisis por factor

Cada factor se parte en tres grupos segun su valor y se compara como
acabaron. Si el grupo ALTO no va mejor que el BAJO, ese factor no
predice; si va peor, esta restando.

| Factor | Grupo | Ops | Media | Buenas | Malas |
|---|---|---|---|---|---|---|
| nota global | bajo | 144 | -1.51 EUR | 4% | 33% |
| nota global | medio | 144 | -2.85 EUR | 4% | 49% |
| nota global | alto | 145 | -2.35 EUR | 7% | 52% |
| puesto en el ranking | bajo | 144 | -2.23 EUR | 6% | 48% |
| puesto en el ranking | medio | 144 | -2.39 EUR | 6% | 46% |
| puesto en el ranking | alto | 145 | -2.10 EUR | 4% | 39% |
| potencial hasta objetivo | bajo | 144 | -2.44 EUR | 5% | 44% |
| potencial hasta objetivo | medio | 144 | -2.54 EUR | 3% | 47% |
| potencial hasta objetivo | alto | 145 | -1.74 EUR | 7% | 43% |
| dispersion | bajo | 144 | -2.15 EUR | 6% | 47% |
| dispersion | medio | 144 | -2.71 EUR | 3% | 46% |
| dispersion | alto | 145 | -1.85 EUR | 6% | 40% |
| % compra fuerte | bajo | 136 | -2.35 EUR | 4% | 43% |
| % compra fuerte | medio | 136 | -1.93 EUR | 7% | 44% |
| % compra fuerte | alto | 137 | -2.39 EUR | 4% | 44% |
| momentum 30d | bajo | 144 | -2.09 EUR | 6% | 44% |
| momentum 30d | medio | 144 | -2.31 EUR | 7% | 46% |
| momentum 30d | alto | 145 | -2.32 EUR | 2% | 43% |
| fuerza relativa | bajo | 144 | -2.64 EUR | 6% | 51% |
| fuerza relativa | medio | 144 | -1.98 EUR | 7% | 42% |
| fuerza relativa | alto | 145 | -2.09 EUR | 3% | 39% |
| RSI | bajo | 144 | -2.18 EUR | 6% | 47% |
| RSI | medio | 144 | -2.55 EUR | 6% | 49% |
| RSI | alto | 145 | -1.99 EUR | 3% | 38% |
| volumen relativo | bajo | 138 | -1.85 EUR | 9% | 44% |
| volumen relativo | medio | 138 | -2.20 EUR | 3% | 41% |
| volumen relativo | alto | 140 | -2.56 EUR | 4% | 44% |
| volatilidad | bajo | 138 | -1.56 EUR | 7% | 36% |
| volatilidad | medio | 138 | -2.11 EUR | 6% | 42% |
| volatilidad | alto | 140 | -2.93 EUR | 3% | 51% |
| liquidez | bajo | 138 | -2.33 EUR | 6% | 46% |
| liquidez | medio | 138 | -2.06 EUR | 4% | 41% |
| liquidez | alto | 140 | -2.22 EUR | 5% | 42% |
| distancia max 52s | bajo | 138 | -1.82 EUR | 6% | 41% |
| distancia max 52s | medio | 138 | -2.03 EUR | 5% | 43% |
| distancia max 52s | alto | 140 | -2.76 EUR | 4% | 46% |
| consenso | buy | 310 | -2.24 EUR | 5% | 43% |
| consenso | strong_buy | 123 | -2.24 EUR | 6% | 48% |
| tendencia tecnica | alcista | 216 | -2.51 EUR | 5% | 45% |
| tendencia tecnica | mixta | 123 | -2.43 EUR | 4% | 47% |
| tendencia tecnica | bajista | 94 | -1.37 EUR | 7% | 38% |
| tendencia analistas | mejorando | 192 | -2.26 EUR | 5% | 45% |
| tendencia analistas | estable | 149 | -2.57 EUR | 6% | 48% |
| tendencia analistas | empeorando | 18 | -2.35 EUR | 6% | 50% |
| regimen de mercado | neutro | 184 | -2.02 EUR | 8% | 44% |
| regimen de mercado | adverso | 134 | -1.57 EUR | 3% | 32% |
| regimen de mercado | favorable | 115 | -3.36 EUR | 3% | 59% |
| catalizador | con catalizador | 17 | -1.74 EUR | 6% | 35% |
| catalizador | sin catalizador | 416 | -2.26 EUR | 5% | 45% |

### Que factor separa mas

Diferencia entre el grupo alto y el bajo. Positivo = mas valor
es mejor. Negativo = el factor esta al reves y penaliza acertar.

| Factor | Bajo | Alto | Diferencia |
|---|---|---|---|
| potencial hasta objetivo | -2.44 | -1.74 | **+0.70 EUR** |
| fuerza relativa | -2.64 | -2.09 | **+0.55 EUR** |
| dispersion | -2.15 | -1.85 | **+0.30 EUR** |
| RSI | -2.18 | -1.99 | **+0.19 EUR** |
| puesto en el ranking | -2.23 | -2.10 | **+0.13 EUR** |
| liquidez | -2.33 | -2.22 | **+0.12 EUR** |
| % compra fuerte | -2.35 | -2.39 | **-0.04 EUR** |
| momentum 30d | -2.09 | -2.32 | **-0.23 EUR** |
| volumen relativo | -1.85 | -2.56 | **-0.71 EUR** |
| nota global | -1.51 | -2.35 | **-0.84 EUR** |
| distancia max 52s | -1.82 | -2.76 | **-0.94 EUR** |
| volatilidad | -1.56 | -2.93 | **-1.37 EUR** |

Los de arriba merecen MAS peso; los de abajo, menos o al reves.
