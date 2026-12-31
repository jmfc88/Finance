# Simulacion en paralelo

Actualizado: 2026-12-31 14:23 · dia 130 de ejecucion
Proxima revision de ponderacion en 5 dias.

- Operaciones cerradas: **505**
- Operaciones abiertas: 73

## Como acabaron

| Estado | Ops | % del total | Media |
|---|---|---|---|
| top | 6 | 1% | +17.71 EUR |
| beneficio | 29 | 6% | +8.65 EUR |
| flojo | 225 | 45% | +1.35 EUR |
| plano | 28 | 6% | -1.61 EUR |
| perdida | 125 | 25% | -7.20 EUR |
| nefasta | 92 | 18% | -7.49 EUR |

## Por tramo del ranking

| Franja | Ops | Media neta | Con 5 EUR+ | Llegaron al suelo | Sesiones |
|---|---|---|---|---|---|---|
| 1-10 | 99 | -1.94% | 7/99 (7%) | 20/99 | 9 |
| 11-20 | 125 | -2.17% | 9/125 (7%) | 22/125 | 9 |
| 21-30 | 281 | -1.81% | 19/281 (7%) | 55/281 | 9 |

## Contra el indice

Lo unico que dice si la seleccion vale. Perder un 2% con el indice
cayendo un 4% es GANARLE al mercado; perderlo con el indice subiendo
un 3% es un desastre. El numero suelto no significa nada.

| Franja | Ops | Operacion | Indice | Diferencia | Ganan al indice |
|---|---|---|---|---|---|
| 1-10 | 54 | -1.44% | -0.15% | **-1.29%** | 18/54 (33%) |
| 11-20 | 75 | -1.18% | -0.58% | **-0.60%** | 36/75 (48%) |
| 21-30 | 189 | -0.44% | -0.63% | **+0.19%** | 97/189 (51%) |

**En conjunto:** -0.79% de media frente a -0.54% del indice, una diferencia de **-0.25%**. 151 de 318 operaciones (47%) batieron a su indice.

La seleccion NO esta aportando: habria salido mejor comprar el
indice. Aqui si toca revisar la ponderacion del scoring.


**Como leerlo:** si la fila `top` no supera claramente a `media` y
`cola`, el score NO esta ordenando bien y hay que revisar los pesos.

## Por motivo de salida

- **plazo maximo**: 90 operaciones, media +0.29%

## Comparacion de reglas de salida

Todas sobre las MISMAS operaciones y los mismos dias.

| Regla | Media | Ops | Total | Aciertos | Peor |
|---|---|---|---|---|---|
| trailing pegado (3%) | -0.48% | 203 | -97.29 EUR | 31/203 | -10.00 EUR |
| escalera + stop vol x4 | -0.57% | 288 | -164.68 EUR | 27/288 | -10.91 EUR |
| escalera + stop vol x2.5 | -1.54% | 325 | -500.24 EUR | 20/325 | -10.63 EUR |
| escalera + stop vol x3 | -1.58% | 320 | -504.08 EUR | 22/320 | -12.76 EUR |
| actual (8% / +5% / 5%) | -1.76% | 154 | -271.30 EUR | 22/154 | -10.00 EUR |
| arranca despues (+8%) | -1.83% | 142 | -259.38 EUR | 22/142 | -10.00 EUR |
| arranca antes (+3%) | -1.90% | 165 | -314.18 EUR | 22/165 | -10.00 EUR |
| LA REAL (escalera 25/08) | -1.93% | 505 | -973.41 EUR | 35/505 | -8.08 EUR |
| trailing suelto (7%) | -2.32% | 138 | -319.97 EUR | 20/138 | -10.00 EUR |
| sin trailing, solo stop | -2.59% | 130 | -337.34 EUR | 17/130 | -10.00 EUR |
| stop corto (5%) | -4.33% | 310 | -1343.40 EUR | 19/310 | -7.00 EUR |

**Como leerlo:** se ordena por MEDIA por operacion, que es lo unico
comparable: cada regla cierra un numero distinto de operaciones, asi
que la que mas aguanta acumula menos total aunque sea mejor. La
columna `Ops` dice sobre cuantas se calcula cada fila. Mira tambien
`Peor`: una regla que gana mas pero con caidas grandes puede no
compensar.

## Conjunto

- Media neta: **-1.93%**
- Aciertos (>= 5 EUR limpios): 35/505 (7%)
- Resultado acumulado ficticio: -973.41 EUR sobre 505 x 100 EUR

## Analisis por factor

Cada factor se parte en tres grupos segun su valor y se compara como
acabaron. Si el grupo ALTO no va mejor que el BAJO, ese factor no
predice; si va peor, esta restando.

| Factor | Grupo | Ops | Media | Buenas | Malas |
|---|---|---|---|---|---|---|
| nota global | bajo | 168 | -1.34 EUR | 7% | 33% |
| nota global | medio | 168 | -2.14 EUR | 7% | 45% |
| nota global | alto | 169 | -2.30 EUR | 7% | 51% |
| puesto en el ranking | bajo | 168 | -2.15 EUR | 7% | 49% |
| puesto en el ranking | medio | 168 | -1.92 EUR | 7% | 43% |
| puesto en el ranking | alto | 169 | -1.71 EUR | 7% | 37% |
| potencial hasta objetivo | bajo | 168 | -2.31 EUR | 6% | 43% |
| potencial hasta objetivo | medio | 168 | -2.39 EUR | 4% | 47% |
| potencial hasta objetivo | alto | 169 | -1.08 EUR | 11% | 39% |
| dispersion | bajo | 168 | -2.13 EUR | 7% | 47% |
| dispersion | medio | 168 | -1.83 EUR | 8% | 42% |
| dispersion | alto | 169 | -1.82 EUR | 7% | 40% |
| % compra fuerte | bajo | 159 | -1.64 EUR | 7% | 39% |
| % compra fuerte | medio | 159 | -1.94 EUR | 8% | 45% |
| % compra fuerte | alto | 159 | -2.26 EUR | 6% | 44% |
| momentum 30d | bajo | 168 | -1.93 EUR | 7% | 43% |
| momentum 30d | medio | 168 | -1.98 EUR | 10% | 44% |
| momentum 30d | alto | 169 | -1.88 EUR | 5% | 41% |
| fuerza relativa | bajo | 168 | -2.46 EUR | 6% | 50% |
| fuerza relativa | medio | 168 | -1.77 EUR | 9% | 41% |
| fuerza relativa | alto | 169 | -1.56 EUR | 6% | 38% |
| RSI | bajo | 168 | -2.01 EUR | 7% | 46% |
| RSI | medio | 168 | -2.03 EUR | 9% | 46% |
| RSI | alto | 169 | -1.75 EUR | 5% | 37% |
| volumen relativo | bajo | 162 | -1.39 EUR | 12% | 42% |
| volumen relativo | medio | 162 | -2.17 EUR | 3% | 41% |
| volumen relativo | alto | 164 | -2.10 EUR | 6% | 42% |
| volatilidad | bajo | 162 | -1.31 EUR | 7% | 35% |
| volatilidad | medio | 162 | -2.30 EUR | 6% | 44% |
| volatilidad | alto | 164 | -2.05 EUR | 7% | 46% |
| liquidez | bajo | 162 | -2.20 EUR | 6% | 44% |
| liquidez | medio | 162 | -1.24 EUR | 9% | 39% |
| liquidez | alto | 164 | -2.22 EUR | 5% | 42% |
| distancia max 52s | bajo | 162 | -1.23 EUR | 10% | 40% |
| distancia max 52s | medio | 162 | -1.83 EUR | 6% | 41% |
| distancia max 52s | alto | 164 | -2.59 EUR | 5% | 45% |
| consenso | buy | 359 | -2.14 EUR | 6% | 43% |
| consenso | strong_buy | 146 | -1.42 EUR | 9% | 44% |
| tendencia tecnica | alcista | 254 | -2.23 EUR | 6% | 44% |
| tendencia tecnica | mixta | 144 | -1.95 EUR | 7% | 44% |
| tendencia tecnica | bajista | 107 | -1.18 EUR | 9% | 39% |
| tendencia analistas | mejorando | 226 | -1.85 EUR | 8% | 43% |
| tendencia analistas | estable | 174 | -2.53 EUR | 6% | 48% |
| tendencia analistas | empeorando | 20 | -1.59 EUR | 10% | 45% |
| regimen de mercado | neutro | 207 | -1.96 EUR | 8% | 44% |
| regimen de mercado | adverso | 183 | -0.99 EUR | 8% | 32% |
| regimen de mercado | favorable | 115 | -3.36 EUR | 3% | 59% |
| catalizador | con catalizador | 17 | -1.74 EUR | 6% | 35% |
| catalizador | sin catalizador | 488 | -1.93 EUR | 7% | 43% |

### Que factor separa mas

Diferencia entre el grupo alto y el bajo. Positivo = mas valor
es mejor. Negativo = el factor esta al reves y penaliza acertar.

| Factor | Bajo | Alto | Diferencia |
|---|---|---|---|
| potencial hasta objetivo | -2.31 | -1.08 | **+1.23 EUR** |
| fuerza relativa | -2.46 | -1.56 | **+0.90 EUR** |
| puesto en el ranking | -2.15 | -1.71 | **+0.43 EUR** |
| dispersion | -2.13 | -1.82 | **+0.31 EUR** |
| RSI | -2.01 | -1.75 | **+0.26 EUR** |
| momentum 30d | -1.93 | -1.88 | **+0.05 EUR** |
| liquidez | -2.20 | -2.22 | **-0.01 EUR** |
| % compra fuerte | -1.64 | -2.26 | **-0.63 EUR** |
| volumen relativo | -1.39 | -2.10 | **-0.71 EUR** |
| volatilidad | -1.31 | -2.05 | **-0.75 EUR** |
| nota global | -1.34 | -2.30 | **-0.96 EUR** |
| distancia max 52s | -1.23 | -2.59 | **-1.37 EUR** |

Los de arriba merecen MAS peso; los de abajo, menos o al reves.
