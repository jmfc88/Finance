# Simulacion en paralelo

Actualizado: 2026-12-24 19:31 · dia 123 de ejecucion
Proxima revision de ponderacion en 12 dias.

- Operaciones cerradas: **497**
- Operaciones abiertas: 67

## Como acabaron

| Estado | Ops | % del total | Media |
|---|---|---|---|
| top | 6 | 1% | +17.71 EUR |
| beneficio | 27 | 5% | +8.71 EUR |
| flojo | 221 | 44% | +1.36 EUR |
| plano | 27 | 5% | -1.66 EUR |
| perdida | 124 | 25% | -7.23 EUR |
| nefasta | 92 | 19% | -7.49 EUR |

## Por tramo del ranking

| Franja | Ops | Media neta | Con 5 EUR+ | Llegaron al suelo | Sesiones |
|---|---|---|---|---|---|---|
| 1-10 | 96 | -2.18% | 5/96 (5%) | 18/96 | 10 |
| 11-20 | 125 | -2.17% | 9/125 (7%) | 22/125 | 9 |
| 21-30 | 276 | -1.84% | 19/276 (7%) | 55/276 | 9 |

## Contra el indice

Lo unico que dice si la seleccion vale. Perder un 2% con el indice
cayendo un 4% es GANARLE al mercado; perderlo con el indice subiendo
un 3% es un desastre. El numero suelto no significa nada.

| Franja | Ops | Operacion | Indice | Diferencia | Ganan al indice |
|---|---|---|---|---|---|
| 1-10 | 51 | -1.85% | -0.40% | **-1.44%** | 17/51 (33%) |
| 11-20 | 75 | -1.18% | -0.58% | **-0.60%** | 36/75 (48%) |
| 21-30 | 184 | -0.44% | -0.73% | **+0.29%** | 97/184 (53%) |

**En conjunto:** -0.85% de media frente a -0.64% del indice, una diferencia de **-0.21%**. 150 de 310 operaciones (48%) batieron a su indice.

La seleccion NO esta aportando: habria salido mejor comprar el
indice. Aqui si toca revisar la ponderacion del scoring.


**Como leerlo:** si la fila `top` no supera claramente a `media` y
`cola`, el score NO esta ordenando bien y hay que revisar los pesos.

## Por motivo de salida

- **plazo maximo**: 87 operaciones, media +0.35%

## Comparacion de reglas de salida

Todas sobre las MISMAS operaciones y los mismos dias.

| Regla | Media | Ops | Total | Aciertos | Peor |
|---|---|---|---|---|---|
| trailing pegado (3%) | -0.54% | 198 | -107.41 EUR | 29/198 | -10.00 EUR |
| escalera + stop vol x4 | -0.61% | 280 | -170.69 EUR | 25/280 | -10.91 EUR |
| escalera + stop vol x2.5 | -1.58% | 317 | -501.68 EUR | 18/317 | -10.63 EUR |
| escalera + stop vol x3 | -1.63% | 312 | -508.50 EUR | 20/312 | -12.76 EUR |
| actual (8% / +5% / 5%) | -1.77% | 151 | -267.11 EUR | 22/151 | -10.00 EUR |
| arranca despues (+8%) | -1.84% | 139 | -255.19 EUR | 22/139 | -10.00 EUR |
| arranca antes (+3%) | -1.89% | 162 | -305.87 EUR | 22/162 | -10.00 EUR |
| LA REAL (escalera 25/08) | -1.99% | 497 | -987.87 EUR | 33/497 | -8.08 EUR |
| trailing suelto (7%) | -2.34% | 135 | -315.78 EUR | 20/135 | -10.00 EUR |
| sin trailing, solo stop | -2.62% | 127 | -333.15 EUR | 17/127 | -10.00 EUR |
| stop corto (5%) | -4.35% | 306 | -1332.21 EUR | 19/306 | -7.00 EUR |

**Como leerlo:** se ordena por MEDIA por operacion, que es lo unico
comparable: cada regla cierra un numero distinto de operaciones, asi
que la que mas aguanta acumula menos total aunque sea mejor. La
columna `Ops` dice sobre cuantas se calcula cada fila. Mira tambien
`Peor`: una regla que gana mas pero con caidas grandes puede no
compensar.

## Conjunto

- Media neta: **-1.99%**
- Aciertos (>= 5 EUR limpios): 33/497 (7%)
- Resultado acumulado ficticio: -987.87 EUR sobre 497 x 100 EUR

## Analisis por factor

Cada factor se parte en tres grupos segun su valor y se compara como
acabaron. Si el grupo ALTO no va mejor que el BAJO, ese factor no
predice; si va peor, esta restando.

| Factor | Grupo | Ops | Media | Buenas | Malas |
|---|---|---|---|---|---|---|
| nota global | bajo | 165 | -1.37 EUR | 7% | 34% |
| nota global | medio | 165 | -2.18 EUR | 7% | 45% |
| nota global | alto | 167 | -2.41 EUR | 6% | 51% |
| puesto en el ranking | bajo | 165 | -2.29 EUR | 6% | 50% |
| puesto en el ranking | medio | 165 | -1.94 EUR | 7% | 43% |
| puesto en el ranking | alto | 167 | -1.74 EUR | 7% | 38% |
| potencial hasta objetivo | bajo | 165 | -2.37 EUR | 6% | 43% |
| potencial hasta objetivo | medio | 165 | -2.36 EUR | 4% | 47% |
| potencial hasta objetivo | alto | 167 | -1.24 EUR | 10% | 40% |
| dispersion | bajo | 165 | -2.18 EUR | 7% | 48% |
| dispersion | medio | 165 | -1.93 EUR | 7% | 43% |
| dispersion | alto | 167 | -1.85 EUR | 6% | 40% |
| % compra fuerte | bajo | 157 | -1.67 EUR | 7% | 39% |
| % compra fuerte | medio | 157 | -1.93 EUR | 8% | 45% |
| % compra fuerte | alto | 157 | -2.34 EUR | 5% | 45% |
| momentum 30d | bajo | 165 | -1.98 EUR | 7% | 44% |
| momentum 30d | medio | 165 | -2.05 EUR | 9% | 45% |
| momentum 30d | alto | 167 | -1.93 EUR | 4% | 41% |
| fuerza relativa | bajo | 165 | -2.44 EUR | 6% | 50% |
| fuerza relativa | medio | 165 | -1.89 EUR | 9% | 43% |
| fuerza relativa | alto | 167 | -1.63 EUR | 5% | 38% |
| RSI | bajo | 165 | -2.00 EUR | 7% | 46% |
| RSI | medio | 165 | -2.10 EUR | 9% | 47% |
| RSI | alto | 167 | -1.86 EUR | 4% | 37% |
| volumen relativo | bajo | 160 | -1.47 EUR | 11% | 42% |
| volumen relativo | medio | 160 | -2.23 EUR | 3% | 42% |
| volumen relativo | alto | 160 | -2.15 EUR | 6% | 42% |
| volatilidad | bajo | 160 | -1.35 EUR | 8% | 36% |
| volatilidad | medio | 160 | -2.31 EUR | 6% | 45% |
| volatilidad | alto | 160 | -2.19 EUR | 6% | 46% |
| liquidez | bajo | 160 | -2.31 EUR | 6% | 46% |
| liquidez | medio | 160 | -1.41 EUR | 9% | 40% |
| liquidez | alto | 160 | -2.13 EUR | 6% | 41% |
| distancia max 52s | bajo | 160 | -1.29 EUR | 9% | 40% |
| distancia max 52s | medio | 160 | -1.91 EUR | 6% | 42% |
| distancia max 52s | alto | 160 | -2.64 EUR | 5% | 45% |
| consenso | buy | 355 | -2.15 EUR | 6% | 43% |
| consenso | strong_buy | 142 | -1.58 EUR | 8% | 45% |
| tendencia tecnica | alcista | 249 | -2.30 EUR | 6% | 44% |
| tendencia tecnica | mixta | 142 | -2.02 EUR | 6% | 45% |
| tendencia tecnica | bajista | 106 | -1.21 EUR | 9% | 40% |
| tendencia analistas | mejorando | 223 | -1.91 EUR | 7% | 43% |
| tendencia analistas | estable | 171 | -2.56 EUR | 6% | 49% |
| tendencia analistas | empeorando | 19 | -1.66 EUR | 11% | 47% |
| regimen de mercado | neutro | 204 | -2.02 EUR | 8% | 44% |
| regimen de mercado | adverso | 178 | -1.06 EUR | 7% | 33% |
| regimen de mercado | favorable | 115 | -3.36 EUR | 3% | 59% |
| catalizador | con catalizador | 17 | -1.74 EUR | 6% | 35% |
| catalizador | sin catalizador | 480 | -2.00 EUR | 7% | 44% |

### Que factor separa mas

Diferencia entre el grupo alto y el bajo. Positivo = mas valor
es mejor. Negativo = el factor esta al reves y penaliza acertar.

| Factor | Bajo | Alto | Diferencia |
|---|---|---|---|
| potencial hasta objetivo | -2.37 | -1.24 | **+1.12 EUR** |
| fuerza relativa | -2.44 | -1.63 | **+0.81 EUR** |
| puesto en el ranking | -2.29 | -1.74 | **+0.55 EUR** |
| dispersion | -2.18 | -1.85 | **+0.33 EUR** |
| liquidez | -2.31 | -2.13 | **+0.19 EUR** |
| RSI | -2.00 | -1.86 | **+0.14 EUR** |
| momentum 30d | -1.98 | -1.93 | **+0.06 EUR** |
| % compra fuerte | -1.67 | -2.34 | **-0.67 EUR** |
| volumen relativo | -1.47 | -2.15 | **-0.68 EUR** |
| volatilidad | -1.35 | -2.19 | **-0.83 EUR** |
| nota global | -1.37 | -2.41 | **-1.04 EUR** |
| distancia max 52s | -1.29 | -2.64 | **-1.35 EUR** |

Los de arriba merecen MAS peso; los de abajo, menos o al reves.
