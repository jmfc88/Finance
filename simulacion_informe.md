# Simulacion en paralelo

Actualizado: 2026-12-11 06:35 · dia 110 de ejecucion
Proxima revision de ponderacion en 10 dias.

- Operaciones cerradas: **450**
- Operaciones abiertas: 65

## Como acabaron

| Estado | Ops | % del total | Media |
|---|---|---|---|
| top | 5 | 1% | +16.70 EUR |
| beneficio | 20 | 4% | +8.59 EUR |
| flojo | 203 | 45% | +1.36 EUR |
| plano | 24 | 5% | -1.72 EUR |
| perdida | 107 | 24% | -7.29 EUR |
| nefasta | 91 | 20% | -7.48 EUR |

## Por tramo del ranking

| Franja | Ops | Media neta | Con 5 EUR+ | Llegaron al suelo | Sesiones |
|---|---|---|---|---|---|---|
| 1-10 | 86 | -2.07% | 5/86 (6%) | 16/86 | 9 |
| 11-20 | 116 | -2.14% | 9/116 (8%) | 21/116 | 9 |
| 21-30 | 248 | -2.19% | 11/248 (4%) | 44/248 | 9 |

## Contra el indice

Lo unico que dice si la seleccion vale. Perder un 2% con el indice
cayendo un 4% es GANARLE al mercado; perderlo con el indice subiendo
un 3% es un desastre. El numero suelto no significa nada.

| Franja | Ops | Operacion | Indice | Diferencia | Ganan al indice |
|---|---|---|---|---|---|
| 1-10 | 41 | -1.54% | -0.38% | **-1.16%** | 14/41 (34%) |
| 11-20 | 66 | -1.00% | -0.55% | **-0.45%** | 34/66 (52%) |
| 21-30 | 156 | -0.76% | -0.41% | **-0.35%** | 78/156 (50%) |

**En conjunto:** -0.94% de media frente a -0.44% del indice, una diferencia de **-0.50%**. 126 de 263 operaciones (48%) batieron a su indice.

La seleccion NO esta aportando: habria salido mejor comprar el
indice. Aqui si toca revisar la ponderacion del scoring.


**Como leerlo:** si la fila `top` no supera claramente a `media` y
`cola`, el score NO esta ordenando bien y hay que revisar los pesos.

## Por motivo de salida

- **plazo maximo**: 73 operaciones, media -0.14%

## Comparacion de reglas de salida

Todas sobre las MISMAS operaciones y los mismos dias.

| Regla | Media | Ops | Total | Aciertos | Peor |
|---|---|---|---|---|---|
| escalera + stop vol x4 | -0.65% | 237 | -153.61 EUR | 19/237 | -10.91 EUR |
| trailing pegado (3%) | -1.01% | 176 | -176.93 EUR | 22/176 | -10.00 EUR |
| escalera + stop vol x2.5 | -1.57% | 270 | -424.18 EUR | 15/270 | -10.63 EUR |
| escalera + stop vol x3 | -1.68% | 265 | -444.81 EUR | 15/265 | -12.76 EUR |
| LA REAL (escalera 25/08) | -2.16% | 450 | -971.02 EUR | 25/450 | -8.08 EUR |
| actual (8% / +5% / 5%) | -2.37% | 134 | -317.14 EUR | 17/134 | -10.00 EUR |
| arranca antes (+3%) | -2.45% | 145 | -355.90 EUR | 17/145 | -10.00 EUR |
| arranca despues (+8%) | -2.48% | 123 | -305.41 EUR | 17/123 | -10.00 EUR |
| trailing suelto (7%) | -3.02% | 120 | -361.82 EUR | 15/120 | -10.00 EUR |
| sin trailing, solo stop | -3.31% | 113 | -374.02 EUR | 13/113 | -10.00 EUR |
| stop corto (5%) | -4.60% | 276 | -1270.05 EUR | 15/276 | -7.00 EUR |

**Como leerlo:** se ordena por MEDIA por operacion, que es lo unico
comparable: cada regla cierra un numero distinto de operaciones, asi
que la que mas aguanta acumula menos total aunque sea mejor. La
columna `Ops` dice sobre cuantas se calcula cada fila. Mira tambien
`Peor`: una regla que gana mas pero con caidas grandes puede no
compensar.

## Conjunto

- Media neta: **-2.16%**
- Aciertos (>= 5 EUR limpios): 25/450 (6%)
- Resultado acumulado ficticio: -971.02 EUR sobre 450 x 100 EUR

## Analisis por factor

Cada factor se parte en tres grupos segun su valor y se compara como
acabaron. Si el grupo ALTO no va mejor que el BAJO, ese factor no
predice; si va peor, esta restando.

| Factor | Grupo | Ops | Media | Buenas | Malas |
|---|---|---|---|---|---|---|
| nota global | bajo | 150 | -1.48 EUR | 5% | 33% |
| nota global | medio | 150 | -2.57 EUR | 5% | 47% |
| nota global | alto | 150 | -2.42 EUR | 7% | 52% |
| puesto en el ranking | bajo | 150 | -2.13 EUR | 7% | 48% |
| puesto en el ranking | medio | 150 | -2.40 EUR | 5% | 45% |
| puesto en el ranking | alto | 150 | -1.94 EUR | 5% | 39% |
| potencial hasta objetivo | bajo | 150 | -2.58 EUR | 5% | 45% |
| potencial hasta objetivo | medio | 150 | -2.46 EUR | 3% | 46% |
| potencial hasta objetivo | alto | 150 | -1.43 EUR | 9% | 41% |
| dispersion | bajo | 150 | -2.10 EUR | 6% | 46% |
| dispersion | medio | 150 | -2.47 EUR | 5% | 46% |
| dispersion | alto | 150 | -1.90 EUR | 5% | 40% |
| % compra fuerte | bajo | 141 | -2.29 EUR | 4% | 43% |
| % compra fuerte | medio | 141 | -1.87 EUR | 7% | 43% |
| % compra fuerte | alto | 142 | -2.32 EUR | 5% | 44% |
| momentum 30d | bajo | 150 | -2.02 EUR | 6% | 43% |
| momentum 30d | medio | 150 | -2.18 EUR | 8% | 46% |
| momentum 30d | alto | 150 | -2.28 EUR | 3% | 43% |
| fuerza relativa | bajo | 150 | -2.52 EUR | 6% | 50% |
| fuerza relativa | medio | 150 | -1.95 EUR | 7% | 43% |
| fuerza relativa | alto | 150 | -2.00 EUR | 3% | 39% |
| RSI | bajo | 150 | -2.05 EUR | 7% | 46% |
| RSI | medio | 150 | -2.30 EUR | 7% | 47% |
| RSI | alto | 150 | -2.12 EUR | 3% | 39% |
| volumen relativo | bajo | 144 | -1.71 EUR | 10% | 44% |
| volumen relativo | medio | 144 | -2.13 EUR | 3% | 40% |
| volumen relativo | alto | 145 | -2.53 EUR | 4% | 44% |
| volatilidad | bajo | 144 | -1.52 EUR | 6% | 35% |
| volatilidad | medio | 144 | -2.27 EUR | 6% | 44% |
| volatilidad | alto | 145 | -2.57 EUR | 4% | 48% |
| liquidez | bajo | 144 | -2.34 EUR | 6% | 46% |
| liquidez | medio | 144 | -1.92 EUR | 5% | 41% |
| liquidez | alto | 145 | -2.10 EUR | 6% | 41% |
| distancia max 52s | bajo | 144 | -1.50 EUR | 8% | 40% |
| distancia max 52s | medio | 144 | -2.06 EUR | 5% | 42% |
| distancia max 52s | alto | 145 | -2.79 EUR | 4% | 46% |
| consenso | buy | 321 | -2.21 EUR | 5% | 43% |
| consenso | strong_buy | 129 | -2.02 EUR | 6% | 47% |
| tendencia tecnica | alcista | 225 | -2.55 EUR | 4% | 46% |
| tendencia tecnica | mixta | 127 | -2.21 EUR | 6% | 46% |
| tendencia tecnica | bajista | 98 | -1.19 EUR | 8% | 37% |
| tendencia analistas | mejorando | 202 | -2.07 EUR | 6% | 44% |
| tendencia analistas | estable | 152 | -2.61 EUR | 6% | 49% |
| tendencia analistas | empeorando | 18 | -2.35 EUR | 6% | 50% |
| regimen de mercado | neutro | 187 | -1.99 EUR | 8% | 44% |
| regimen de mercado | adverso | 148 | -1.43 EUR | 4% | 32% |
| regimen de mercado | favorable | 115 | -3.36 EUR | 3% | 59% |
| catalizador | con catalizador | 17 | -1.74 EUR | 6% | 35% |
| catalizador | sin catalizador | 433 | -2.17 EUR | 6% | 44% |

### Que factor separa mas

Diferencia entre el grupo alto y el bajo. Positivo = mas valor
es mejor. Negativo = el factor esta al reves y penaliza acertar.

| Factor | Bajo | Alto | Diferencia |
|---|---|---|---|
| potencial hasta objetivo | -2.58 | -1.43 | **+1.15 EUR** |
| fuerza relativa | -2.52 | -2.00 | **+0.51 EUR** |
| liquidez | -2.34 | -2.10 | **+0.24 EUR** |
| dispersion | -2.10 | -1.90 | **+0.21 EUR** |
| puesto en el ranking | -2.13 | -1.94 | **+0.19 EUR** |
| % compra fuerte | -2.29 | -2.32 | **-0.04 EUR** |
| RSI | -2.05 | -2.12 | **-0.07 EUR** |
| momentum 30d | -2.02 | -2.28 | **-0.26 EUR** |
| volumen relativo | -1.71 | -2.53 | **-0.82 EUR** |
| nota global | -1.48 | -2.42 | **-0.94 EUR** |
| volatilidad | -1.52 | -2.57 | **-1.05 EUR** |
| distancia max 52s | -1.50 | -2.79 | **-1.29 EUR** |

Los de arriba merecen MAS peso; los de abajo, menos o al reves.
