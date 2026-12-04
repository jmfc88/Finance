# Simulacion en paralelo

Actualizado: 2026-12-04 10:41 · dia 103 de ejecucion
Proxima revision de ponderacion en 2 dias.

- Operaciones cerradas: **426**
- Operaciones abiertas: 65

## Como acabaron

| Estado | Ops | % del total | Media |
|---|---|---|---|
| top | 4 | 1% | +16.71 EUR |
| beneficio | 18 | 4% | +8.53 EUR |
| flojo | 190 | 45% | +1.33 EUR |
| plano | 22 | 5% | -1.74 EUR |
| perdida | 105 | 25% | -7.31 EUR |
| nefasta | 87 | 20% | -7.45 EUR |

## Por tramo del ranking

| Franja | Ops | Media neta | Con 5 EUR+ | Llegaron al suelo | Sesiones |
|---|---|---|---|---|---|---|
| 1-10 | 83 | -2.07% | 5/83 (6%) | 16/83 | 9 |
| 11-20 | 109 | -2.30% | 8/109 (7%) | 19/109 | 9 |
| 21-30 | 234 | -2.38% | 9/234 (4%) | 37/234 | 9 |

## Contra el indice

Lo unico que dice si la seleccion vale. Perder un 2% con el indice
cayendo un 4% es GANARLE al mercado; perderlo con el indice subiendo
un 3% es un desastre. El numero suelto no significa nada.

| Franja | Ops | Operacion | Indice | Diferencia | Ganan al indice |
|---|---|---|---|---|---|
| 1-10 | 38 | -1.50% | -0.54% | **-0.96%** | 13/38 (34%) |
| 11-20 | 59 | -1.16% | -0.61% | **-0.55%** | 31/59 (53%) |
| 21-30 | 143 | -0.97% | -0.24% | **-0.74%** | 68/143 (48%) |

**En conjunto:** -1.10% de media frente a -0.38% del indice, una diferencia de **-0.73%**. 112 de 240 operaciones (47%) batieron a su indice.

La seleccion NO esta aportando: habria salido mejor comprar el
indice. Aqui si toca revisar la ponderacion del scoring.


**Como leerlo:** si la fila `top` no supera claramente a `media` y
`cola`, el score NO esta ordenando bien y hay que revisar los pesos.

## Por motivo de salida

- **plazo maximo**: 66 operaciones, media -0.33%

## Comparacion de reglas de salida

Todas sobre las MISMAS operaciones y los mismos dias.

| Regla | Media | Ops | Total | Aciertos | Peor |
|---|---|---|---|---|---|
| escalera + stop vol x4 | -0.82% | 217 | -177.55 EUR | 16/217 | -10.91 EUR |
| trailing pegado (3%) | -1.29% | 162 | -209.70 EUR | 20/162 | -10.00 EUR |
| escalera + stop vol x2.5 | -1.58% | 247 | -390.28 EUR | 14/247 | -10.63 EUR |
| escalera + stop vol x3 | -1.66% | 242 | -401.73 EUR | 14/242 | -12.76 EUR |
| LA REAL (escalera 25/08) | -2.30% | 426 | -980.21 EUR | 22/426 | -8.08 EUR |
| actual (8% / +5% / 5%) | -2.73% | 124 | -338.99 EUR | 15/124 | -10.00 EUR |
| arranca antes (+3%) | -2.79% | 134 | -373.94 EUR | 15/134 | -10.00 EUR |
| arranca despues (+8%) | -2.89% | 114 | -328.91 EUR | 15/114 | -10.00 EUR |
| trailing suelto (7%) | -3.30% | 113 | -373.11 EUR | 14/113 | -10.00 EUR |
| sin trailing, solo stop | -3.63% | 106 | -385.31 EUR | 12/106 | -10.00 EUR |
| stop corto (5%) | -4.72% | 259 | -1221.87 EUR | 14/259 | -7.00 EUR |

**Como leerlo:** se ordena por MEDIA por operacion, que es lo unico
comparable: cada regla cierra un numero distinto de operaciones, asi
que la que mas aguanta acumula menos total aunque sea mejor. La
columna `Ops` dice sobre cuantas se calcula cada fila. Mira tambien
`Peor`: una regla que gana mas pero con caidas grandes puede no
compensar.

## Conjunto

- Media neta: **-2.30%**
- Aciertos (>= 5 EUR limpios): 22/426 (5%)
- Resultado acumulado ficticio: -980.21 EUR sobre 426 x 100 EUR

## Analisis por factor

Cada factor se parte en tres grupos segun su valor y se compara como
acabaron. Si el grupo ALTO no va mejor que el BAJO, ese factor no
predice; si va peor, esta restando.

| Factor | Grupo | Ops | Media | Buenas | Malas |
|---|---|---|---|---|---|---|
| nota global | bajo | 142 | -1.54 EUR | 4% | 33% |
| nota global | medio | 142 | -2.96 EUR | 4% | 50% |
| nota global | alto | 142 | -2.39 EUR | 7% | 52% |
| puesto en el ranking | bajo | 142 | -2.21 EUR | 6% | 48% |
| puesto en el ranking | medio | 142 | -2.55 EUR | 6% | 47% |
| puesto en el ranking | alto | 142 | -2.14 EUR | 4% | 40% |
| potencial hasta objetivo | bajo | 142 | -2.50 EUR | 5% | 44% |
| potencial hasta objetivo | medio | 142 | -2.64 EUR | 4% | 48% |
| potencial hasta objetivo | alto | 142 | -1.77 EUR | 7% | 43% |
| dispersion | bajo | 142 | -2.20 EUR | 6% | 48% |
| dispersion | medio | 142 | -2.69 EUR | 4% | 46% |
| dispersion | alto | 142 | -2.01 EUR | 6% | 42% |
| % compra fuerte | bajo | 134 | -2.48 EUR | 4% | 44% |
| % compra fuerte | medio | 134 | -1.91 EUR | 7% | 44% |
| % compra fuerte | alto | 134 | -2.48 EUR | 4% | 45% |
| momentum 30d | bajo | 142 | -2.11 EUR | 6% | 44% |
| momentum 30d | medio | 142 | -2.28 EUR | 7% | 46% |
| momentum 30d | alto | 142 | -2.51 EUR | 2% | 45% |
| fuerza relativa | bajo | 142 | -2.57 EUR | 6% | 51% |
| fuerza relativa | medio | 142 | -2.15 EUR | 7% | 44% |
| fuerza relativa | alto | 142 | -2.19 EUR | 3% | 40% |
| RSI | bajo | 142 | -2.17 EUR | 6% | 46% |
| RSI | medio | 142 | -2.54 EUR | 6% | 49% |
| RSI | alto | 142 | -2.19 EUR | 3% | 40% |
| volumen relativo | bajo | 136 | -1.91 EUR | 9% | 45% |
| volumen relativo | medio | 136 | -2.26 EUR | 3% | 42% |
| volumen relativo | alto | 137 | -2.63 EUR | 4% | 45% |
| volatilidad | bajo | 136 | -1.70 EUR | 7% | 38% |
| volatilidad | medio | 136 | -2.07 EUR | 6% | 42% |
| volatilidad | alto | 137 | -3.04 EUR | 3% | 52% |
| liquidez | bajo | 136 | -2.44 EUR | 5% | 46% |
| liquidez | medio | 136 | -2.08 EUR | 5% | 42% |
| liquidez | alto | 137 | -2.28 EUR | 5% | 43% |
| distancia max 52s | bajo | 136 | -1.79 EUR | 6% | 40% |
| distancia max 52s | medio | 136 | -2.16 EUR | 5% | 44% |
| distancia max 52s | alto | 137 | -2.85 EUR | 4% | 47% |
| consenso | buy | 305 | -2.30 EUR | 5% | 44% |
| consenso | strong_buy | 121 | -2.31 EUR | 6% | 49% |
| tendencia tecnica | alcista | 211 | -2.60 EUR | 5% | 46% |
| tendencia tecnica | mixta | 121 | -2.51 EUR | 4% | 48% |
| tendencia tecnica | bajista | 94 | -1.37 EUR | 7% | 38% |
| tendencia analistas | mejorando | 190 | -2.32 EUR | 5% | 45% |
| tendencia analistas | estable | 145 | -2.67 EUR | 6% | 50% |
| tendencia analistas | empeorando | 18 | -2.35 EUR | 6% | 50% |
| regimen de mercado | neutro | 184 | -2.02 EUR | 8% | 44% |
| regimen de mercado | adverso | 127 | -1.75 EUR | 3% | 34% |
| regimen de mercado | favorable | 115 | -3.36 EUR | 3% | 59% |
| catalizador | con catalizador | 17 | -1.74 EUR | 6% | 35% |
| catalizador | sin catalizador | 409 | -2.32 EUR | 5% | 45% |

### Que factor separa mas

Diferencia entre el grupo alto y el bajo. Positivo = mas valor
es mejor. Negativo = el factor esta al reves y penaliza acertar.

| Factor | Bajo | Alto | Diferencia |
|---|---|---|---|
| potencial hasta objetivo | -2.50 | -1.77 | **+0.73 EUR** |
| fuerza relativa | -2.57 | -2.19 | **+0.38 EUR** |
| dispersion | -2.20 | -2.01 | **+0.19 EUR** |
| liquidez | -2.44 | -2.28 | **+0.16 EUR** |
| puesto en el ranking | -2.21 | -2.14 | **+0.07 EUR** |
| % compra fuerte | -2.48 | -2.48 | **-0.00 EUR** |
| RSI | -2.17 | -2.19 | **-0.02 EUR** |
| momentum 30d | -2.11 | -2.51 | **-0.40 EUR** |
| volumen relativo | -1.91 | -2.63 | **-0.73 EUR** |
| nota global | -1.54 | -2.39 | **-0.85 EUR** |
| distancia max 52s | -1.79 | -2.85 | **-1.06 EUR** |
| volatilidad | -1.70 | -3.04 | **-1.34 EUR** |

Los de arriba merecen MAS peso; los de abajo, menos o al reves.
