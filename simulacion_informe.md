# Simulacion en paralelo

Actualizado: 2026-12-30 23:38 · dia 129 de ejecucion
Proxima revision de ponderacion en 6 dias.

- Operaciones cerradas: **503**
- Operaciones abiertas: 75

## Como acabaron

| Estado | Ops | % del total | Media |
|---|---|---|---|
| top | 6 | 1% | +17.71 EUR |
| beneficio | 29 | 6% | +8.65 EUR |
| flojo | 224 | 45% | +1.35 EUR |
| plano | 28 | 6% | -1.61 EUR |
| perdida | 124 | 25% | -7.23 EUR |
| nefasta | 92 | 18% | -7.49 EUR |

## Por tramo del ranking

| Franja | Ops | Media neta | Con 5 EUR+ | Llegaron al suelo | Sesiones |
|---|---|---|---|---|---|---|
| 1-10 | 99 | -1.94% | 7/99 (7%) | 20/99 | 9 |
| 11-20 | 125 | -2.17% | 9/125 (7%) | 22/125 | 9 |
| 21-30 | 279 | -1.82% | 19/279 (7%) | 55/279 | 9 |

## Contra el indice

Lo unico que dice si la seleccion vale. Perder un 2% con el indice
cayendo un 4% es GANARLE al mercado; perderlo con el indice subiendo
un 3% es un desastre. El numero suelto no significa nada.

| Franja | Ops | Operacion | Indice | Diferencia | Ganan al indice |
|---|---|---|---|---|---|
| 1-10 | 54 | -1.44% | -0.15% | **-1.29%** | 18/54 (33%) |
| 11-20 | 75 | -1.18% | -0.58% | **-0.60%** | 36/75 (48%) |
| 21-30 | 187 | -0.43% | -0.65% | **+0.22%** | 97/187 (52%) |

**En conjunto:** -0.78% de media frente a -0.55% del indice, una diferencia de **-0.23%**. 151 de 316 operaciones (48%) batieron a su indice.

La seleccion NO esta aportando: habria salido mejor comprar el
indice. Aqui si toca revisar la ponderacion del scoring.


**Como leerlo:** si la fila `top` no supera claramente a `media` y
`cola`, el score NO esta ordenando bien y hay que revisar los pesos.

## Por motivo de salida

- **plazo maximo**: 89 operaciones, media +0.34%

## Comparacion de reglas de salida

Todas sobre las MISMAS operaciones y los mismos dias.

| Regla | Media | Ops | Total | Aciertos | Peor |
|---|---|---|---|---|---|
| trailing pegado (3%) | -0.46% | 202 | -93.15 EUR | 31/202 | -10.00 EUR |
| escalera + stop vol x4 | -0.54% | 286 | -153.09 EUR | 27/286 | -10.91 EUR |
| escalera + stop vol x2.5 | -1.52% | 323 | -492.11 EUR | 20/323 | -10.63 EUR |
| escalera + stop vol x3 | -1.56% | 318 | -495.13 EUR | 22/318 | -12.76 EUR |
| actual (8% / +5% / 5%) | -1.75% | 153 | -267.16 EUR | 22/153 | -10.00 EUR |
| arranca despues (+8%) | -1.81% | 141 | -255.24 EUR | 22/141 | -10.00 EUR |
| arranca antes (+3%) | -1.89% | 164 | -310.04 EUR | 22/164 | -10.00 EUR |
| LA REAL (escalera 25/08) | -1.93% | 503 | -970.27 EUR | 35/503 | -8.08 EUR |
| trailing suelto (7%) | -2.31% | 137 | -315.83 EUR | 20/137 | -10.00 EUR |
| sin trailing, solo stop | -2.58% | 129 | -333.20 EUR | 17/129 | -10.00 EUR |
| stop corto (5%) | -4.33% | 309 | -1339.26 EUR | 19/309 | -7.00 EUR |

**Como leerlo:** se ordena por MEDIA por operacion, que es lo unico
comparable: cada regla cierra un numero distinto de operaciones, asi
que la que mas aguanta acumula menos total aunque sea mejor. La
columna `Ops` dice sobre cuantas se calcula cada fila. Mira tambien
`Peor`: una regla que gana mas pero con caidas grandes puede no
compensar.

## Conjunto

- Media neta: **-1.93%**
- Aciertos (>= 5 EUR limpios): 35/503 (7%)
- Resultado acumulado ficticio: -970.27 EUR sobre 503 x 100 EUR

## Analisis por factor

Cada factor se parte en tres grupos segun su valor y se compara como
acabaron. Si el grupo ALTO no va mejor que el BAJO, ese factor no
predice; si va peor, esta restando.

| Factor | Grupo | Ops | Media | Buenas | Malas |
|---|---|---|---|---|---|---|
| nota global | bajo | 167 | -1.30 EUR | 7% | 33% |
| nota global | medio | 167 | -2.18 EUR | 7% | 45% |
| nota global | alto | 169 | -2.30 EUR | 7% | 51% |
| puesto en el ranking | bajo | 167 | -2.11 EUR | 7% | 49% |
| puesto en el ranking | medio | 167 | -1.96 EUR | 7% | 43% |
| puesto en el ranking | alto | 169 | -1.71 EUR | 7% | 37% |
| potencial hasta objetivo | bajo | 167 | -2.33 EUR | 6% | 43% |
| potencial hasta objetivo | medio | 167 | -2.38 EUR | 4% | 47% |
| potencial hasta objetivo | alto | 169 | -1.08 EUR | 11% | 39% |
| dispersion | bajo | 167 | -2.10 EUR | 7% | 47% |
| dispersion | medio | 167 | -1.90 EUR | 8% | 43% |
| dispersion | alto | 169 | -1.79 EUR | 7% | 39% |
| % compra fuerte | bajo | 158 | -1.69 EUR | 6% | 39% |
| % compra fuerte | medio | 158 | -1.89 EUR | 8% | 44% |
| % compra fuerte | alto | 159 | -2.26 EUR | 6% | 44% |
| momentum 30d | bajo | 167 | -1.95 EUR | 7% | 44% |
| momentum 30d | medio | 167 | -2.01 EUR | 10% | 44% |
| momentum 30d | alto | 169 | -1.83 EUR | 5% | 41% |
| fuerza relativa | bajo | 167 | -2.43 EUR | 6% | 50% |
| fuerza relativa | medio | 167 | -1.84 EUR | 9% | 42% |
| fuerza relativa | alto | 169 | -1.53 EUR | 6% | 37% |
| RSI | bajo | 167 | -2.03 EUR | 7% | 46% |
| RSI | medio | 167 | -2.02 EUR | 9% | 46% |
| RSI | alto | 169 | -1.75 EUR | 5% | 37% |
| volumen relativo | bajo | 162 | -1.39 EUR | 12% | 42% |
| volumen relativo | medio | 162 | -2.20 EUR | 3% | 41% |
| volumen relativo | alto | 162 | -2.08 EUR | 6% | 42% |
| volatilidad | bajo | 162 | -1.33 EUR | 7% | 35% |
| volatilidad | medio | 162 | -2.33 EUR | 6% | 45% |
| volatilidad | alto | 162 | -2.01 EUR | 7% | 45% |
| liquidez | bajo | 162 | -2.20 EUR | 6% | 44% |
| liquidez | medio | 162 | -1.26 EUR | 9% | 39% |
| liquidez | alto | 162 | -2.20 EUR | 6% | 42% |
| distancia max 52s | bajo | 162 | -1.23 EUR | 10% | 40% |
| distancia max 52s | medio | 162 | -1.83 EUR | 6% | 41% |
| distancia max 52s | alto | 162 | -2.61 EUR | 5% | 44% |
| consenso | buy | 357 | -2.14 EUR | 6% | 43% |
| consenso | strong_buy | 146 | -1.42 EUR | 9% | 44% |
| tendencia tecnica | alcista | 252 | -2.23 EUR | 6% | 44% |
| tendencia tecnica | mixta | 144 | -1.95 EUR | 7% | 44% |
| tendencia tecnica | bajista | 107 | -1.18 EUR | 9% | 39% |
| tendencia analistas | mejorando | 226 | -1.85 EUR | 8% | 43% |
| tendencia analistas | estable | 172 | -2.54 EUR | 6% | 48% |
| tendencia analistas | empeorando | 20 | -1.59 EUR | 10% | 45% |
| regimen de mercado | neutro | 205 | -1.97 EUR | 8% | 44% |
| regimen de mercado | adverso | 183 | -0.99 EUR | 8% | 32% |
| regimen de mercado | favorable | 115 | -3.36 EUR | 3% | 59% |
| catalizador | con catalizador | 17 | -1.74 EUR | 6% | 35% |
| catalizador | sin catalizador | 486 | -1.94 EUR | 7% | 43% |

### Que factor separa mas

Diferencia entre el grupo alto y el bajo. Positivo = mas valor
es mejor. Negativo = el factor esta al reves y penaliza acertar.

| Factor | Bajo | Alto | Diferencia |
|---|---|---|---|
| potencial hasta objetivo | -2.33 | -1.08 | **+1.25 EUR** |
| fuerza relativa | -2.43 | -1.53 | **+0.90 EUR** |
| puesto en el ranking | -2.11 | -1.71 | **+0.40 EUR** |
| dispersion | -2.10 | -1.79 | **+0.31 EUR** |
| RSI | -2.03 | -1.75 | **+0.28 EUR** |
| momentum 30d | -1.95 | -1.83 | **+0.12 EUR** |
| liquidez | -2.20 | -2.20 | **+0.00 EUR** |
| % compra fuerte | -1.69 | -2.26 | **-0.57 EUR** |
| volatilidad | -1.33 | -2.01 | **-0.68 EUR** |
| volumen relativo | -1.39 | -2.08 | **-0.70 EUR** |
| nota global | -1.30 | -2.30 | **-1.00 EUR** |
| distancia max 52s | -1.23 | -2.61 | **-1.38 EUR** |

Los de arriba merecen MAS peso; los de abajo, menos o al reves.
