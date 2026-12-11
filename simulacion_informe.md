# Simulacion en paralelo

Actualizado: 2026-12-11 09:15 · dia 110 de ejecucion
Proxima revision de ponderacion en 10 dias.

- Operaciones cerradas: **465**
- Operaciones abiertas: 51

## Como acabaron

| Estado | Ops | % del total | Media |
|---|---|---|---|
| top | 6 | 1% | +17.71 EUR |
| beneficio | 24 | 5% | +8.67 EUR |
| flojo | 210 | 45% | +1.36 EUR |
| plano | 24 | 5% | -1.72 EUR |
| perdida | 110 | 24% | -7.27 EUR |
| nefasta | 91 | 20% | -7.48 EUR |

## Por tramo del ranking

| Franja | Ops | Media neta | Con 5 EUR+ | Llegaron al suelo | Sesiones |
|---|---|---|---|---|---|---|
| 1-10 | 88 | -2.08% | 5/88 (6%) | 17/88 | 9 |
| 11-20 | 117 | -2.12% | 9/117 (8%) | 22/117 | 9 |
| 21-30 | 260 | -1.89% | 16/260 (6%) | 51/260 | 9 |

## Contra el indice

Lo unico que dice si la seleccion vale. Perder un 2% con el indice
cayendo un 4% es GANARLE al mercado; perderlo con el indice subiendo
un 3% es un desastre. El numero suelto no significa nada.

| Franja | Ops | Operacion | Indice | Diferencia | Ganan al indice |
|---|---|---|---|---|---|
| 1-10 | 43 | -1.58% | -0.33% | **-1.24%** | 15/43 (35%) |
| 11-20 | 67 | -0.97% | -0.61% | **-0.37%** | 35/67 (52%) |
| 21-30 | 168 | -0.39% | -0.58% | **+0.19%** | 88/168 (52%) |

**En conjunto:** -0.71% de media frente a -0.55% del indice, una diferencia de **-0.17%**. 138 de 278 operaciones (50%) batieron a su indice.

La seleccion NO esta aportando: habria salido mejor comprar el
indice. Aqui si toca revisar la ponderacion del scoring.


**Como leerlo:** si la fila `top` no supera claramente a `media` y
`cola`, el score NO esta ordenando bien y hay que revisar los pesos.

## Por motivo de salida

- **plazo maximo**: 76 operaciones, media +0.30%

## Comparacion de reglas de salida

Todas sobre las MISMAS operaciones y los mismos dias.

| Regla | Media | Ops | Total | Aciertos | Peor |
|---|---|---|---|---|---|
| escalera + stop vol x4 | -0.45% | 251 | -113.98 EUR | 23/251 | -10.91 EUR |
| trailing pegado (3%) | -0.62% | 187 | -115.19 EUR | 27/187 | -10.00 EUR |
| escalera + stop vol x2.5 | -1.43% | 285 | -406.20 EUR | 18/285 | -10.63 EUR |
| escalera + stop vol x3 | -1.54% | 280 | -430.62 EUR | 18/280 | -12.76 EUR |
| actual (8% / +5% / 5%) | -1.96% | 140 | -274.89 EUR | 20/140 | -10.00 EUR |
| LA REAL (escalera 25/08) | -1.98% | 465 | -922.33 EUR | 30/465 | -8.08 EUR |
| arranca despues (+8%) | -2.05% | 128 | -262.97 EUR | 20/128 | -10.00 EUR |
| arranca antes (+3%) | -2.08% | 151 | -313.65 EUR | 20/151 | -10.00 EUR |
| trailing suelto (7%) | -2.61% | 124 | -323.56 EUR | 18/124 | -10.00 EUR |
| sin trailing, solo stop | -2.94% | 116 | -340.93 EUR | 15/116 | -10.00 EUR |
| stop corto (5%) | -4.45% | 284 | -1262.99 EUR | 17/284 | -7.00 EUR |

**Como leerlo:** se ordena por MEDIA por operacion, que es lo unico
comparable: cada regla cierra un numero distinto de operaciones, asi
que la que mas aguanta acumula menos total aunque sea mejor. La
columna `Ops` dice sobre cuantas se calcula cada fila. Mira tambien
`Peor`: una regla que gana mas pero con caidas grandes puede no
compensar.

## Conjunto

- Media neta: **-1.98%**
- Aciertos (>= 5 EUR limpios): 30/465 (6%)
- Resultado acumulado ficticio: -922.33 EUR sobre 465 x 100 EUR

## Analisis por factor

Cada factor se parte en tres grupos segun su valor y se compara como
acabaron. Si el grupo ALTO no va mejor que el BAJO, ese factor no
predice; si va peor, esta restando.

| Factor | Grupo | Ops | Media | Buenas | Malas |
|---|---|---|---|---|---|---|
| nota global | bajo | 155 | -1.15 EUR | 6% | 31% |
| nota global | medio | 155 | -2.39 EUR | 6% | 47% |
| nota global | alto | 155 | -2.41 EUR | 6% | 52% |
| puesto en el ranking | bajo | 155 | -2.25 EUR | 6% | 49% |
| puesto en el ranking | medio | 155 | -1.83 EUR | 7% | 42% |
| puesto en el ranking | alto | 155 | -1.87 EUR | 6% | 39% |
| potencial hasta objetivo | bajo | 155 | -2.39 EUR | 6% | 43% |
| potencial hasta objetivo | medio | 155 | -2.37 EUR | 4% | 46% |
| potencial hasta objetivo | alto | 155 | -1.19 EUR | 10% | 40% |
| dispersion | bajo | 155 | -2.09 EUR | 6% | 46% |
| dispersion | medio | 155 | -2.11 EUR | 7% | 45% |
| dispersion | alto | 155 | -1.75 EUR | 6% | 39% |
| % compra fuerte | bajo | 146 | -1.83 EUR | 5% | 40% |
| % compra fuerte | medio | 146 | -1.89 EUR | 8% | 45% |
| % compra fuerte | alto | 147 | -2.20 EUR | 5% | 43% |
| momentum 30d | bajo | 155 | -1.95 EUR | 6% | 43% |
| momentum 30d | medio | 155 | -1.87 EUR | 10% | 44% |
| momentum 30d | alto | 155 | -2.13 EUR | 3% | 43% |
| fuerza relativa | bajo | 155 | -2.44 EUR | 6% | 50% |
| fuerza relativa | medio | 155 | -1.72 EUR | 9% | 41% |
| fuerza relativa | alto | 155 | -1.79 EUR | 4% | 38% |
| RSI | bajo | 155 | -1.85 EUR | 8% | 45% |
| RSI | medio | 155 | -2.08 EUR | 8% | 46% |
| RSI | alto | 155 | -2.03 EUR | 3% | 39% |
| volumen relativo | bajo | 149 | -1.61 EUR | 10% | 43% |
| volumen relativo | medio | 149 | -2.09 EUR | 3% | 40% |
| volumen relativo | alto | 150 | -2.12 EUR | 6% | 43% |
| volatilidad | bajo | 149 | -1.33 EUR | 7% | 34% |
| volatilidad | medio | 149 | -2.27 EUR | 6% | 44% |
| volatilidad | alto | 150 | -2.22 EUR | 6% | 47% |
| liquidez | bajo | 149 | -2.30 EUR | 6% | 46% |
| liquidez | medio | 149 | -1.39 EUR | 7% | 38% |
| liquidez | alto | 150 | -2.14 EUR | 6% | 42% |
| distancia max 52s | bajo | 149 | -1.15 EUR | 9% | 38% |
| distancia max 52s | medio | 149 | -2.04 EUR | 5% | 43% |
| distancia max 52s | alto | 150 | -2.63 EUR | 5% | 45% |
| consenso | buy | 332 | -2.10 EUR | 6% | 42% |
| consenso | strong_buy | 133 | -1.68 EUR | 8% | 46% |
| tendencia tecnica | alcista | 233 | -2.29 EUR | 6% | 44% |
| tendencia tecnica | mixta | 130 | -2.18 EUR | 5% | 46% |
| tendencia tecnica | bajista | 102 | -1.03 EUR | 10% | 37% |
| tendencia analistas | mejorando | 206 | -1.98 EUR | 7% | 44% |
| tendencia analistas | estable | 158 | -2.44 EUR | 7% | 48% |
| tendencia analistas | empeorando | 18 | -2.35 EUR | 6% | 50% |
| regimen de mercado | neutro | 191 | -1.93 EUR | 8% | 43% |
| regimen de mercado | adverso | 159 | -1.05 EUR | 7% | 32% |
| regimen de mercado | favorable | 115 | -3.36 EUR | 3% | 59% |
| catalizador | con catalizador | 17 | -1.74 EUR | 6% | 35% |
| catalizador | sin catalizador | 448 | -1.99 EUR | 6% | 44% |

### Que factor separa mas

Diferencia entre el grupo alto y el bajo. Positivo = mas valor
es mejor. Negativo = el factor esta al reves y penaliza acertar.

| Factor | Bajo | Alto | Diferencia |
|---|---|---|---|
| potencial hasta objetivo | -2.39 | -1.19 | **+1.21 EUR** |
| fuerza relativa | -2.44 | -1.79 | **+0.65 EUR** |
| puesto en el ranking | -2.25 | -1.87 | **+0.38 EUR** |
| dispersion | -2.09 | -1.75 | **+0.34 EUR** |
| liquidez | -2.30 | -2.14 | **+0.17 EUR** |
| momentum 30d | -1.95 | -2.13 | **-0.18 EUR** |
| RSI | -1.85 | -2.03 | **-0.18 EUR** |
| % compra fuerte | -1.83 | -2.20 | **-0.37 EUR** |
| volumen relativo | -1.61 | -2.12 | **-0.51 EUR** |
| volatilidad | -1.33 | -2.22 | **-0.89 EUR** |
| nota global | -1.15 | -2.41 | **-1.26 EUR** |
| distancia max 52s | -1.15 | -2.63 | **-1.48 EUR** |

Los de arriba merecen MAS peso; los de abajo, menos o al reves.
