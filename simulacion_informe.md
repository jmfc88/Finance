# Simulacion en paralelo

Actualizado: 2026-12-16 09:31 · dia 115 de ejecucion
Proxima revision de ponderacion en 5 dias.

- Operaciones cerradas: **484**
- Operaciones abiertas: 52

## Como acabaron

| Estado | Ops | % del total | Media |
|---|---|---|---|
| top | 6 | 1% | +17.71 EUR |
| beneficio | 25 | 5% | +8.75 EUR |
| flojo | 217 | 45% | +1.37 EUR |
| plano | 26 | 5% | -1.72 EUR |
| perdida | 118 | 24% | -7.30 EUR |
| nefasta | 92 | 19% | -7.49 EUR |

## Por tramo del ranking

| Franja | Ops | Media neta | Con 5 EUR+ | Llegaron al suelo | Sesiones |
|---|---|---|---|---|---|---|
| 1-10 | 92 | -2.11% | 5/92 (5%) | 18/92 | 9 |
| 11-20 | 119 | -2.14% | 9/119 (8%) | 22/119 | 9 |
| 21-30 | 273 | -1.92% | 17/273 (6%) | 53/273 | 9 |

## Contra el indice

Lo unico que dice si la seleccion vale. Perder un 2% con el indice
cayendo un 4% es GANARLE al mercado; perderlo con el indice subiendo
un 3% es un desastre. El numero suelto no significa nada.

| Franja | Ops | Operacion | Indice | Diferencia | Ganan al indice |
|---|---|---|---|---|---|
| 1-10 | 47 | -1.68% | -0.49% | **-1.19%** | 17/47 (36%) |
| 11-20 | 69 | -1.05% | -0.64% | **-0.41%** | 36/69 (52%) |
| 21-30 | 181 | -0.54% | -0.75% | **+0.21%** | 95/181 (52%) |

**En conjunto:** -0.84% de media frente a -0.68% del indice, una diferencia de **-0.16%**. 148 de 297 operaciones (50%) batieron a su indice.

La seleccion NO esta aportando: habria salido mejor comprar el
indice. Aqui si toca revisar la ponderacion del scoring.


**Como leerlo:** si la fila `top` no supera claramente a `media` y
`cola`, el score NO esta ordenando bien y hay que revisar los pesos.

## Por motivo de salida

- **plazo maximo**: 82 operaciones, media +0.38%

## Comparacion de reglas de salida

Todas sobre las MISMAS operaciones y los mismos dias.

| Regla | Media | Ops | Total | Aciertos | Peor |
|---|---|---|---|---|---|
| escalera + stop vol x4 | -0.54% | 268 | -143.53 EUR | 24/268 | -10.91 EUR |
| trailing pegado (3%) | -0.55% | 193 | -106.56 EUR | 28/193 | -10.00 EUR |
| escalera + stop vol x2.5 | -1.51% | 304 | -458.63 EUR | 18/304 | -10.63 EUR |
| escalera + stop vol x3 | -1.58% | 299 | -473.44 EUR | 19/299 | -12.76 EUR |
| actual (8% / +5% / 5%) | -1.82% | 146 | -266.26 EUR | 21/146 | -10.00 EUR |
| arranca despues (+8%) | -1.90% | 134 | -254.34 EUR | 21/134 | -10.00 EUR |
| arranca antes (+3%) | -1.94% | 157 | -305.02 EUR | 21/157 | -10.00 EUR |
| LA REAL (escalera 25/08) | -2.01% | 484 | -973.34 EUR | 31/484 | -8.08 EUR |
| trailing suelto (7%) | -2.42% | 130 | -314.93 EUR | 19/130 | -10.00 EUR |
| sin trailing, solo stop | -2.72% | 122 | -332.30 EUR | 16/122 | -10.00 EUR |
| stop corto (5%) | -4.40% | 298 | -1310.36 EUR | 18/298 | -7.00 EUR |

**Como leerlo:** se ordena por MEDIA por operacion, que es lo unico
comparable: cada regla cierra un numero distinto de operaciones, asi
que la que mas aguanta acumula menos total aunque sea mejor. La
columna `Ops` dice sobre cuantas se calcula cada fila. Mira tambien
`Peor`: una regla que gana mas pero con caidas grandes puede no
compensar.

## Conjunto

- Media neta: **-2.01%**
- Aciertos (>= 5 EUR limpios): 31/484 (6%)
- Resultado acumulado ficticio: -973.34 EUR sobre 484 x 100 EUR

## Analisis por factor

Cada factor se parte en tres grupos segun su valor y se compara como
acabaron. Si el grupo ALTO no va mejor que el BAJO, ese factor no
predice; si va peor, esta restando.

| Factor | Grupo | Ops | Media | Buenas | Malas |
|---|---|---|---|---|---|---|
| nota global | bajo | 161 | -1.41 EUR | 6% | 34% |
| nota global | medio | 161 | -2.29 EUR | 7% | 46% |
| nota global | alto | 162 | -2.34 EUR | 6% | 51% |
| puesto en el ranking | bajo | 161 | -2.28 EUR | 6% | 49% |
| puesto en el ranking | medio | 161 | -1.84 EUR | 7% | 42% |
| puesto en el ranking | alto | 162 | -1.92 EUR | 6% | 39% |
| potencial hasta objetivo | bajo | 161 | -2.42 EUR | 6% | 43% |
| potencial hasta objetivo | medio | 161 | -2.42 EUR | 4% | 47% |
| potencial hasta objetivo | alto | 162 | -1.20 EUR | 10% | 40% |
| dispersion | bajo | 161 | -2.07 EUR | 7% | 47% |
| dispersion | medio | 161 | -2.01 EUR | 7% | 43% |
| dispersion | alto | 162 | -1.95 EUR | 6% | 40% |
| % compra fuerte | bajo | 152 | -1.85 EUR | 6% | 41% |
| % compra fuerte | medio | 152 | -1.97 EUR | 8% | 45% |
| % compra fuerte | alto | 154 | -2.19 EUR | 5% | 42% |
| momentum 30d | bajo | 161 | -1.92 EUR | 7% | 43% |
| momentum 30d | medio | 161 | -2.14 EUR | 9% | 45% |
| momentum 30d | alto | 162 | -1.98 EUR | 4% | 41% |
| fuerza relativa | bajo | 161 | -2.38 EUR | 6% | 49% |
| fuerza relativa | medio | 161 | -1.93 EUR | 9% | 43% |
| fuerza relativa | alto | 162 | -1.73 EUR | 4% | 38% |
| RSI | bajo | 161 | -1.91 EUR | 7% | 45% |
| RSI | medio | 161 | -2.13 EUR | 9% | 47% |
| RSI | alto | 162 | -2.00 EUR | 3% | 38% |
| volumen relativo | bajo | 155 | -1.58 EUR | 10% | 43% |
| volumen relativo | medio | 155 | -2.19 EUR | 3% | 41% |
| volumen relativo | alto | 157 | -2.14 EUR | 6% | 43% |
| volatilidad | bajo | 155 | -1.37 EUR | 7% | 35% |
| volatilidad | medio | 155 | -2.29 EUR | 6% | 45% |
| volatilidad | alto | 157 | -2.25 EUR | 6% | 47% |
| liquidez | bajo | 155 | -2.28 EUR | 6% | 45% |
| liquidez | medio | 155 | -1.43 EUR | 8% | 39% |
| liquidez | alto | 157 | -2.21 EUR | 6% | 42% |
| distancia max 52s | bajo | 155 | -1.34 EUR | 9% | 40% |
| distancia max 52s | medio | 155 | -1.89 EUR | 6% | 41% |
| distancia max 52s | alto | 157 | -2.68 EUR | 4% | 45% |
| consenso | buy | 345 | -2.20 EUR | 6% | 43% |
| consenso | strong_buy | 139 | -1.54 EUR | 8% | 45% |
| tendencia tecnica | alcista | 245 | -2.31 EUR | 5% | 44% |
| tendencia tecnica | mixta | 137 | -2.20 EUR | 6% | 47% |
| tendencia tecnica | bajista | 102 | -1.03 EUR | 10% | 37% |
| tendencia analistas | mejorando | 213 | -2.00 EUR | 7% | 44% |
| tendencia analistas | estable | 168 | -2.51 EUR | 7% | 48% |
| tendencia analistas | empeorando | 19 | -1.66 EUR | 11% | 47% |
| regimen de mercado | neutro | 201 | -1.95 EUR | 8% | 43% |
| regimen de mercado | adverso | 168 | -1.16 EUR | 7% | 33% |
| regimen de mercado | favorable | 115 | -3.36 EUR | 3% | 59% |
| catalizador | con catalizador | 17 | -1.74 EUR | 6% | 35% |
| catalizador | sin catalizador | 467 | -2.02 EUR | 6% | 44% |

### Que factor separa mas

Diferencia entre el grupo alto y el bajo. Positivo = mas valor
es mejor. Negativo = el factor esta al reves y penaliza acertar.

| Factor | Bajo | Alto | Diferencia |
|---|---|---|---|
| potencial hasta objetivo | -2.42 | -1.20 | **+1.22 EUR** |
| fuerza relativa | -2.38 | -1.73 | **+0.65 EUR** |
| puesto en el ranking | -2.28 | -1.92 | **+0.36 EUR** |
| dispersion | -2.07 | -1.95 | **+0.13 EUR** |
| liquidez | -2.28 | -2.21 | **+0.06 EUR** |
| momentum 30d | -1.92 | -1.98 | **-0.06 EUR** |
| RSI | -1.91 | -2.00 | **-0.09 EUR** |
| % compra fuerte | -1.85 | -2.19 | **-0.34 EUR** |
| volumen relativo | -1.58 | -2.14 | **-0.56 EUR** |
| volatilidad | -1.37 | -2.25 | **-0.88 EUR** |
| nota global | -1.41 | -2.34 | **-0.93 EUR** |
| distancia max 52s | -1.34 | -2.68 | **-1.35 EUR** |

Los de arriba merecen MAS peso; los de abajo, menos o al reves.
