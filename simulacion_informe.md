# Simulacion en paralelo

Actualizado: 2026-12-16 12:20 · dia 115 de ejecucion
Proxima revision de ponderacion en 5 dias.

- Operaciones cerradas: **485**
- Operaciones abiertas: 53

## Como acabaron

| Estado | Ops | % del total | Media |
|---|---|---|---|
| top | 6 | 1% | +17.71 EUR |
| beneficio | 25 | 5% | +8.75 EUR |
| flojo | 217 | 45% | +1.37 EUR |
| plano | 26 | 5% | -1.72 EUR |
| perdida | 119 | 25% | -7.31 EUR |
| nefasta | 92 | 19% | -7.49 EUR |

## Por tramo del ranking

| Franja | Ops | Media neta | Con 5 EUR+ | Llegaron al suelo | Sesiones |
|---|---|---|---|---|---|---|
| 1-10 | 92 | -2.11% | 5/92 (5%) | 18/92 | 9 |
| 11-20 | 120 | -2.19% | 9/120 (8%) | 22/120 | 9 |
| 21-30 | 273 | -1.92% | 17/273 (6%) | 53/273 | 9 |

## Contra el indice

Lo unico que dice si la seleccion vale. Perder un 2% con el indice
cayendo un 4% es GANARLE al mercado; perderlo con el indice subiendo
un 3% es un desastre. El numero suelto no significa nada.

| Franja | Ops | Operacion | Indice | Diferencia | Ganan al indice |
|---|---|---|---|---|---|
| 1-10 | 47 | -1.68% | -0.49% | **-1.19%** | 17/47 (36%) |
| 11-20 | 70 | -1.15% | -0.64% | **-0.51%** | 36/70 (51%) |
| 21-30 | 181 | -0.54% | -0.75% | **+0.21%** | 95/181 (52%) |

**En conjunto:** -0.87% de media frente a -0.68% del indice, una diferencia de **-0.18%**. 148 de 298 operaciones (50%) batieron a su indice.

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
| trailing pegado (3%) | -0.55% | 193 | -106.56 EUR | 28/193 | -10.00 EUR |
| escalera + stop vol x4 | -0.56% | 269 | -151.49 EUR | 24/269 | -10.91 EUR |
| escalera + stop vol x2.5 | -1.52% | 305 | -463.60 EUR | 18/305 | -10.63 EUR |
| escalera + stop vol x3 | -1.60% | 300 | -479.41 EUR | 19/300 | -12.76 EUR |
| actual (8% / +5% / 5%) | -1.82% | 146 | -266.26 EUR | 21/146 | -10.00 EUR |
| arranca despues (+8%) | -1.90% | 134 | -254.34 EUR | 21/134 | -10.00 EUR |
| arranca antes (+3%) | -1.94% | 157 | -305.02 EUR | 21/157 | -10.00 EUR |
| LA REAL (escalera 25/08) | -2.02% | 485 | -981.42 EUR | 31/485 | -8.08 EUR |
| trailing suelto (7%) | -2.42% | 130 | -314.93 EUR | 19/130 | -10.00 EUR |
| sin trailing, solo stop | -2.72% | 122 | -332.30 EUR | 16/122 | -10.00 EUR |
| stop corto (5%) | -4.41% | 299 | -1317.36 EUR | 18/299 | -7.00 EUR |

**Como leerlo:** se ordena por MEDIA por operacion, que es lo unico
comparable: cada regla cierra un numero distinto de operaciones, asi
que la que mas aguanta acumula menos total aunque sea mejor. La
columna `Ops` dice sobre cuantas se calcula cada fila. Mira tambien
`Peor`: una regla que gana mas pero con caidas grandes puede no
compensar.

## Conjunto

- Media neta: **-2.02%**
- Aciertos (>= 5 EUR limpios): 31/485 (6%)
- Resultado acumulado ficticio: -981.42 EUR sobre 485 x 100 EUR

## Analisis por factor

Cada factor se parte en tres grupos segun su valor y se compara como
acabaron. Si el grupo ALTO no va mejor que el BAJO, ese factor no
predice; si va peor, esta restando.

| Factor | Grupo | Ops | Media | Buenas | Malas |
|---|---|---|---|---|---|---|
| nota global | bajo | 161 | -1.41 EUR | 6% | 34% |
| nota global | medio | 161 | -2.29 EUR | 7% | 46% |
| nota global | alto | 163 | -2.37 EUR | 6% | 51% |
| puesto en el ranking | bajo | 161 | -2.28 EUR | 6% | 49% |
| puesto en el ranking | medio | 161 | -1.91 EUR | 7% | 43% |
| puesto en el ranking | alto | 163 | -1.88 EUR | 6% | 39% |
| potencial hasta objetivo | bajo | 161 | -2.42 EUR | 6% | 43% |
| potencial hasta objetivo | medio | 161 | -2.47 EUR | 4% | 47% |
| potencial hasta objetivo | alto | 163 | -1.19 EUR | 10% | 40% |
| dispersion | bajo | 161 | -2.12 EUR | 7% | 47% |
| dispersion | medio | 161 | -2.03 EUR | 7% | 43% |
| dispersion | alto | 163 | -1.93 EUR | 6% | 40% |
| % compra fuerte | bajo | 153 | -1.89 EUR | 6% | 41% |
| % compra fuerte | medio | 153 | -1.89 EUR | 8% | 44% |
| % compra fuerte | alto | 153 | -2.27 EUR | 5% | 43% |
| momentum 30d | bajo | 161 | -1.94 EUR | 7% | 43% |
| momentum 30d | medio | 161 | -2.12 EUR | 9% | 45% |
| momentum 30d | alto | 163 | -2.02 EUR | 4% | 42% |
| fuerza relativa | bajo | 161 | -2.44 EUR | 6% | 50% |
| fuerza relativa | medio | 161 | -1.93 EUR | 9% | 43% |
| fuerza relativa | alto | 163 | -1.71 EUR | 4% | 38% |
| RSI | bajo | 161 | -1.97 EUR | 7% | 46% |
| RSI | medio | 161 | -2.07 EUR | 9% | 46% |
| RSI | alto | 163 | -2.03 EUR | 3% | 39% |
| volumen relativo | bajo | 156 | -1.62 EUR | 10% | 43% |
| volumen relativo | medio | 156 | -2.17 EUR | 3% | 41% |
| volumen relativo | alto | 156 | -2.16 EUR | 6% | 43% |
| volatilidad | bajo | 156 | -1.41 EUR | 7% | 35% |
| volatilidad | medio | 156 | -2.27 EUR | 6% | 44% |
| volatilidad | alto | 156 | -2.27 EUR | 6% | 47% |
| liquidez | bajo | 156 | -2.31 EUR | 6% | 46% |
| liquidez | medio | 156 | -1.47 EUR | 8% | 40% |
| liquidez | alto | 156 | -2.17 EUR | 6% | 42% |
| distancia max 52s | bajo | 156 | -1.38 EUR | 9% | 40% |
| distancia max 52s | medio | 156 | -1.87 EUR | 6% | 41% |
| distancia max 52s | alto | 156 | -2.71 EUR | 4% | 46% |
| consenso | buy | 346 | -2.22 EUR | 6% | 43% |
| consenso | strong_buy | 139 | -1.54 EUR | 8% | 45% |
| tendencia tecnica | alcista | 245 | -2.31 EUR | 5% | 44% |
| tendencia tecnica | mixta | 137 | -2.20 EUR | 6% | 47% |
| tendencia tecnica | bajista | 103 | -1.10 EUR | 10% | 38% |
| tendencia analistas | mejorando | 214 | -2.03 EUR | 7% | 44% |
| tendencia analistas | estable | 168 | -2.51 EUR | 7% | 48% |
| tendencia analistas | empeorando | 19 | -1.66 EUR | 11% | 47% |
| regimen de mercado | neutro | 201 | -1.95 EUR | 8% | 43% |
| regimen de mercado | adverso | 169 | -1.20 EUR | 7% | 33% |
| regimen de mercado | favorable | 115 | -3.36 EUR | 3% | 59% |
| catalizador | con catalizador | 17 | -1.74 EUR | 6% | 35% |
| catalizador | sin catalizador | 468 | -2.03 EUR | 6% | 44% |

### Que factor separa mas

Diferencia entre el grupo alto y el bajo. Positivo = mas valor
es mejor. Negativo = el factor esta al reves y penaliza acertar.

| Factor | Bajo | Alto | Diferencia |
|---|---|---|---|
| potencial hasta objetivo | -2.42 | -1.19 | **+1.24 EUR** |
| fuerza relativa | -2.44 | -1.71 | **+0.73 EUR** |
| puesto en el ranking | -2.28 | -1.88 | **+0.39 EUR** |
| dispersion | -2.12 | -1.93 | **+0.19 EUR** |
| liquidez | -2.31 | -2.17 | **+0.14 EUR** |
| RSI | -1.97 | -2.03 | **-0.07 EUR** |
| momentum 30d | -1.94 | -2.02 | **-0.08 EUR** |
| % compra fuerte | -1.89 | -2.27 | **-0.38 EUR** |
| volumen relativo | -1.62 | -2.16 | **-0.54 EUR** |
| volatilidad | -1.41 | -2.27 | **-0.86 EUR** |
| nota global | -1.41 | -2.37 | **-0.97 EUR** |
| distancia max 52s | -1.38 | -2.71 | **-1.33 EUR** |

Los de arriba merecen MAS peso; los de abajo, menos o al reves.
