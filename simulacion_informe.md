# Simulacion en paralelo

Actualizado: 2026-12-03 07:02 · dia 102 de ejecucion
Proxima revision de ponderacion en 3 dias.

- Operaciones cerradas: **411**
- Operaciones abiertas: 73

## Como acabaron

| Estado | Ops | % del total | Media |
|---|---|---|---|
| top | 4 | 1% | +16.71 EUR |
| beneficio | 18 | 4% | +8.53 EUR |
| flojo | 177 | 43% | +1.34 EUR |
| plano | 20 | 5% | -1.81 EUR |
| perdida | 105 | 26% | -7.31 EUR |
| nefasta | 87 | 21% | -7.45 EUR |

## Por tramo del ranking

| Franja | Ops | Media neta | Con 5 EUR+ | Llegaron al suelo | Sesiones |
|---|---|---|---|---|---|---|
| 1-10 | 81 | -2.15% | 5/81 (6%) | 16/81 | 9 |
| 11-20 | 105 | -2.46% | 8/105 (8%) | 17/105 | 9 |
| 21-30 | 225 | -2.50% | 9/225 (4%) | 37/225 | 9 |

## Contra el indice

Lo unico que dice si la seleccion vale. Perder un 2% con el indice
cayendo un 4% es GANARLE al mercado; perderlo con el indice subiendo
un 3% es un desastre. El numero suelto no significa nada.

| Franja | Ops | Operacion | Indice | Diferencia | Ganan al indice |
|---|---|---|---|---|---|
| 1-10 | 36 | -1.64% | -0.82% | **-0.82%** | 13/36 (36%) |
| 11-20 | 55 | -1.37% | -0.69% | **-0.68%** | 28/55 (51%) |
| 21-30 | 134 | -1.08% | -0.31% | **-0.77%** | 64/134 (48%) |

**En conjunto:** -1.24% de media frente a -0.49% del indice, una diferencia de **-0.76%**. 105 de 225 operaciones (47%) batieron a su indice.

La seleccion NO esta aportando: habria salido mejor comprar el
indice. Aqui si toca revisar la ponderacion del scoring.


**Como leerlo:** si la fila `top` no supera claramente a `media` y
`cola`, el score NO esta ordenando bien y hay que revisar los pesos.

## Por motivo de salida

- **plazo maximo**: 60 operaciones, media -0.41%

## Comparacion de reglas de salida

Todas sobre las MISMAS operaciones y los mismos dias.

| Regla | Media | Ops | Total | Aciertos | Peor |
|---|---|---|---|---|---|
| escalera + stop vol x4 | -0.79% | 202 | -158.60 EUR | 16/202 | -10.91 EUR |
| trailing pegado (3%) | -1.40% | 155 | -217.13 EUR | 20/155 | -10.00 EUR |
| escalera + stop vol x2.5 | -1.54% | 232 | -357.95 EUR | 14/232 | -10.63 EUR |
| escalera + stop vol x3 | -1.66% | 227 | -376.08 EUR | 14/227 | -12.76 EUR |
| LA REAL (escalera 25/08) | -2.42% | 411 | -994.87 EUR | 22/411 | -8.08 EUR |
| arranca antes (+3%) | -2.85% | 128 | -365.33 EUR | 15/128 | -10.00 EUR |
| actual (8% / +5% / 5%) | -2.90% | 118 | -342.11 EUR | 15/118 | -10.00 EUR |
| arranca despues (+8%) | -3.07% | 108 | -332.03 EUR | 15/108 | -10.00 EUR |
| trailing suelto (7%) | -3.52% | 107 | -376.23 EUR | 14/107 | -10.00 EUR |
| sin trailing, solo stop | -3.88% | 100 | -388.43 EUR | 12/100 | -10.00 EUR |
| stop corto (5%) | -4.82% | 251 | -1210.99 EUR | 14/251 | -7.00 EUR |

**Como leerlo:** se ordena por MEDIA por operacion, que es lo unico
comparable: cada regla cierra un numero distinto de operaciones, asi
que la que mas aguanta acumula menos total aunque sea mejor. La
columna `Ops` dice sobre cuantas se calcula cada fila. Mira tambien
`Peor`: una regla que gana mas pero con caidas grandes puede no
compensar.

## Conjunto

- Media neta: **-2.42%**
- Aciertos (>= 5 EUR limpios): 22/411 (5%)
- Resultado acumulado ficticio: -994.87 EUR sobre 411 x 100 EUR

## Analisis por factor

Cada factor se parte en tres grupos segun su valor y se compara como
acabaron. Si el grupo ALTO no va mejor que el BAJO, ese factor no
predice; si va peor, esta restando.

| Factor | Grupo | Ops | Media | Buenas | Malas |
|---|---|---|---|---|---|---|
| nota global | bajo | 137 | -1.59 EUR | 4% | 34% |
| nota global | medio | 137 | -3.33 EUR | 4% | 54% |
| nota global | alto | 137 | -2.35 EUR | 7% | 52% |
| puesto en el ranking | bajo | 137 | -2.28 EUR | 6% | 49% |
| puesto en el ranking | medio | 137 | -2.64 EUR | 7% | 50% |
| puesto en el ranking | alto | 137 | -2.34 EUR | 4% | 42% |
| potencial hasta objetivo | bajo | 137 | -2.60 EUR | 5% | 46% |
| potencial hasta objetivo | medio | 137 | -2.72 EUR | 4% | 49% |
| potencial hasta objetivo | alto | 137 | -1.94 EUR | 7% | 45% |
| dispersion | bajo | 137 | -2.37 EUR | 6% | 50% |
| dispersion | medio | 137 | -2.84 EUR | 4% | 48% |
| dispersion | alto | 137 | -2.05 EUR | 6% | 42% |
| % compra fuerte | bajo | 129 | -2.60 EUR | 4% | 46% |
| % compra fuerte | medio | 129 | -1.93 EUR | 7% | 45% |
| % compra fuerte | alto | 130 | -2.69 EUR | 5% | 47% |
| momentum 30d | bajo | 137 | -2.21 EUR | 7% | 46% |
| momentum 30d | medio | 137 | -2.39 EUR | 7% | 47% |
| momentum 30d | alto | 137 | -2.66 EUR | 3% | 47% |
| fuerza relativa | bajo | 137 | -2.65 EUR | 6% | 52% |
| fuerza relativa | medio | 137 | -2.43 EUR | 7% | 47% |
| fuerza relativa | alto | 137 | -2.18 EUR | 4% | 42% |
| RSI | bajo | 137 | -2.19 EUR | 7% | 47% |
| RSI | medio | 137 | -2.73 EUR | 7% | 51% |
| RSI | alto | 137 | -2.34 EUR | 3% | 42% |
| volumen relativo | bajo | 131 | -1.96 EUR | 9% | 46% |
| volumen relativo | medio | 131 | -2.44 EUR | 3% | 44% |
| volumen relativo | alto | 132 | -2.78 EUR | 4% | 46% |
| volatilidad | bajo | 131 | -1.79 EUR | 7% | 39% |
| volatilidad | medio | 131 | -2.17 EUR | 6% | 44% |
| volatilidad | alto | 132 | -3.21 EUR | 3% | 54% |
| liquidez | bajo | 131 | -2.53 EUR | 5% | 47% |
| liquidez | medio | 131 | -2.24 EUR | 5% | 44% |
| liquidez | alto | 132 | -2.41 EUR | 5% | 45% |
| distancia max 52s | bajo | 131 | -1.91 EUR | 6% | 42% |
| distancia max 52s | medio | 131 | -2.30 EUR | 5% | 46% |
| distancia max 52s | alto | 132 | -2.97 EUR | 5% | 48% |
| consenso | buy | 293 | -2.43 EUR | 5% | 45% |
| consenso | strong_buy | 118 | -2.39 EUR | 6% | 50% |
| tendencia tecnica | alcista | 204 | -2.70 EUR | 5% | 48% |
| tendencia tecnica | mixta | 116 | -2.69 EUR | 4% | 50% |
| tendencia tecnica | bajista | 91 | -1.45 EUR | 8% | 40% |
| tendencia analistas | mejorando | 185 | -2.42 EUR | 5% | 46% |
| tendencia analistas | estable | 141 | -2.79 EUR | 6% | 51% |
| tendencia analistas | empeorando | 16 | -2.66 EUR | 6% | 56% |
| regimen de mercado | neutro | 183 | -2.04 EUR | 8% | 44% |
| regimen de mercado | favorable | 115 | -3.36 EUR | 3% | 59% |
| regimen de mercado | adverso | 113 | -2.09 EUR | 4% | 38% |
| catalizador | con catalizador | 16 | -1.90 EUR | 6% | 38% |
| catalizador | sin catalizador | 395 | -2.44 EUR | 5% | 47% |

### Que factor separa mas

Diferencia entre el grupo alto y el bajo. Positivo = mas valor
es mejor. Negativo = el factor esta al reves y penaliza acertar.

| Factor | Bajo | Alto | Diferencia |
|---|---|---|---|
| potencial hasta objetivo | -2.60 | -1.94 | **+0.66 EUR** |
| fuerza relativa | -2.65 | -2.18 | **+0.47 EUR** |
| dispersion | -2.37 | -2.05 | **+0.31 EUR** |
| liquidez | -2.53 | -2.41 | **+0.11 EUR** |
| puesto en el ranking | -2.28 | -2.34 | **-0.05 EUR** |
| % compra fuerte | -2.60 | -2.69 | **-0.08 EUR** |
| RSI | -2.19 | -2.34 | **-0.15 EUR** |
| momentum 30d | -2.21 | -2.66 | **-0.45 EUR** |
| nota global | -1.59 | -2.35 | **-0.76 EUR** |
| volumen relativo | -1.96 | -2.78 | **-0.82 EUR** |
| distancia max 52s | -1.91 | -2.97 | **-1.06 EUR** |
| volatilidad | -1.79 | -3.21 | **-1.42 EUR** |

Los de arriba merecen MAS peso; los de abajo, menos o al reves.
