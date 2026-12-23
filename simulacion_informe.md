# Simulacion en paralelo

Actualizado: 2026-12-23 07:12 · dia 122 de ejecucion
**Revision nº8 disponible.** Pega este informe en el chat para decidir la ponderacion.

- Operaciones cerradas: **495**
- Operaciones abiertas: 65

## Como acabaron

| Estado | Ops | % del total | Media |
|---|---|---|---|
| top | 6 | 1% | +17.71 EUR |
| beneficio | 27 | 5% | +8.71 EUR |
| flojo | 220 | 44% | +1.36 EUR |
| plano | 26 | 5% | -1.72 EUR |
| perdida | 124 | 25% | -7.23 EUR |
| nefasta | 92 | 19% | -7.49 EUR |

## Por tramo del ranking

| Franja | Ops | Media neta | Con 5 EUR+ | Llegaron al suelo | Sesiones |
|---|---|---|---|---|---|---|
| 1-10 | 95 | -2.20% | 5/95 (5%) | 18/95 | 9 |
| 11-20 | 124 | -2.20% | 9/124 (7%) | 22/124 | 9 |
| 21-30 | 276 | -1.84% | 19/276 (7%) | 55/276 | 9 |

## Contra el indice

Lo unico que dice si la seleccion vale. Perder un 2% con el indice
cayendo un 4% es GANARLE al mercado; perderlo con el indice subiendo
un 3% es un desastre. El numero suelto no significa nada.

| Franja | Ops | Operacion | Indice | Diferencia | Ganan al indice |
|---|---|---|---|---|---|
| 1-10 | 50 | -1.88% | -0.49% | **-1.40%** | 17/50 (34%) |
| 11-20 | 74 | -1.21% | -0.63% | **-0.59%** | 36/74 (49%) |
| 21-30 | 184 | -0.44% | -0.73% | **+0.29%** | 97/184 (53%) |

**En conjunto:** -0.86% de media frente a -0.67% del indice, una diferencia de **-0.20%**. 150 de 308 operaciones (49%) batieron a su indice.

La seleccion NO esta aportando: habria salido mejor comprar el
indice. Aqui si toca revisar la ponderacion del scoring.


**Como leerlo:** si la fila `top` no supera claramente a `media` y
`cola`, el score NO esta ordenando bien y hay que revisar los pesos.

## Por motivo de salida

- **plazo maximo**: 86 operaciones, media +0.36%

## Comparacion de reglas de salida

Todas sobre las MISMAS operaciones y los mismos dias.

| Regla | Media | Ops | Total | Aciertos | Peor |
|---|---|---|---|---|---|
| trailing pegado (3%) | -0.54% | 197 | -107.31 EUR | 29/197 | -10.00 EUR |
| escalera + stop vol x4 | -0.60% | 278 | -165.50 EUR | 25/278 | -10.91 EUR |
| escalera + stop vol x2.5 | -1.57% | 315 | -493.25 EUR | 18/315 | -10.63 EUR |
| escalera + stop vol x3 | -1.61% | 310 | -499.19 EUR | 20/310 | -12.76 EUR |
| actual (8% / +5% / 5%) | -1.78% | 150 | -267.01 EUR | 22/150 | -10.00 EUR |
| arranca despues (+8%) | -1.85% | 138 | -255.09 EUR | 22/138 | -10.00 EUR |
| arranca antes (+3%) | -1.90% | 161 | -305.77 EUR | 22/161 | -10.00 EUR |
| LA REAL (escalera 25/08) | -2.00% | 495 | -988.77 EUR | 33/495 | -8.08 EUR |
| trailing suelto (7%) | -2.36% | 134 | -315.68 EUR | 20/134 | -10.00 EUR |
| sin trailing, solo stop | -2.64% | 126 | -333.05 EUR | 17/126 | -10.00 EUR |
| stop corto (5%) | -4.37% | 305 | -1332.11 EUR | 19/305 | -7.00 EUR |

**Como leerlo:** se ordena por MEDIA por operacion, que es lo unico
comparable: cada regla cierra un numero distinto de operaciones, asi
que la que mas aguanta acumula menos total aunque sea mejor. La
columna `Ops` dice sobre cuantas se calcula cada fila. Mira tambien
`Peor`: una regla que gana mas pero con caidas grandes puede no
compensar.

## Conjunto

- Media neta: **-2.00%**
- Aciertos (>= 5 EUR limpios): 33/495 (7%)
- Resultado acumulado ficticio: -988.77 EUR sobre 495 x 100 EUR

## Analisis por factor

Cada factor se parte en tres grupos segun su valor y se compara como
acabaron. Si el grupo ALTO no va mejor que el BAJO, ese factor no
predice; si va peor, esta restando.

| Factor | Grupo | Ops | Media | Buenas | Malas |
|---|---|---|---|---|---|---|
| nota global | bajo | 165 | -1.37 EUR | 7% | 34% |
| nota global | medio | 165 | -2.16 EUR | 7% | 45% |
| nota global | alto | 165 | -2.46 EUR | 6% | 52% |
| puesto en el ranking | bajo | 165 | -2.34 EUR | 6% | 50% |
| puesto en el ranking | medio | 165 | -1.84 EUR | 8% | 42% |
| puesto en el ranking | alto | 165 | -1.82 EUR | 6% | 38% |
| potencial hasta objetivo | bajo | 165 | -2.36 EUR | 6% | 44% |
| potencial hasta objetivo | medio | 165 | -2.42 EUR | 4% | 47% |
| potencial hasta objetivo | alto | 165 | -1.21 EUR | 10% | 40% |
| dispersion | bajo | 165 | -2.19 EUR | 7% | 48% |
| dispersion | medio | 165 | -1.91 EUR | 7% | 43% |
| dispersion | alto | 165 | -1.89 EUR | 6% | 40% |
| % compra fuerte | bajo | 156 | -1.69 EUR | 7% | 40% |
| % compra fuerte | medio | 156 | -1.95 EUR | 8% | 45% |
| % compra fuerte | alto | 157 | -2.33 EUR | 5% | 45% |
| momentum 30d | bajo | 165 | -1.98 EUR | 7% | 44% |
| momentum 30d | medio | 165 | -2.11 EUR | 9% | 45% |
| momentum 30d | alto | 165 | -1.90 EUR | 4% | 41% |
| fuerza relativa | bajo | 165 | -2.44 EUR | 6% | 50% |
| fuerza relativa | medio | 165 | -1.89 EUR | 9% | 43% |
| fuerza relativa | alto | 165 | -1.66 EUR | 5% | 38% |
| RSI | bajo | 165 | -2.00 EUR | 7% | 46% |
| RSI | medio | 165 | -2.16 EUR | 9% | 48% |
| RSI | alto | 165 | -1.83 EUR | 4% | 37% |
| volumen relativo | bajo | 159 | -1.45 EUR | 11% | 42% |
| volumen relativo | medio | 159 | -2.29 EUR | 3% | 43% |
| volumen relativo | alto | 160 | -2.14 EUR | 6% | 42% |
| volatilidad | bajo | 159 | -1.37 EUR | 8% | 36% |
| volatilidad | medio | 159 | -2.32 EUR | 6% | 45% |
| volatilidad | alto | 160 | -2.19 EUR | 6% | 46% |
| liquidez | bajo | 159 | -2.33 EUR | 6% | 46% |
| liquidez | medio | 159 | -1.36 EUR | 9% | 40% |
| liquidez | alto | 160 | -2.18 EUR | 6% | 42% |
| distancia max 52s | bajo | 159 | -1.36 EUR | 9% | 40% |
| distancia max 52s | medio | 159 | -1.88 EUR | 6% | 42% |
| distancia max 52s | alto | 160 | -2.64 EUR | 5% | 45% |
| consenso | buy | 353 | -2.17 EUR | 6% | 43% |
| consenso | strong_buy | 142 | -1.58 EUR | 8% | 45% |
| tendencia tecnica | alcista | 248 | -2.31 EUR | 6% | 44% |
| tendencia tecnica | mixta | 141 | -2.04 EUR | 6% | 45% |
| tendencia tecnica | bajista | 106 | -1.21 EUR | 9% | 40% |
| tendencia analistas | mejorando | 222 | -1.92 EUR | 7% | 44% |
| tendencia analistas | estable | 170 | -2.58 EUR | 6% | 49% |
| tendencia analistas | empeorando | 19 | -1.66 EUR | 11% | 47% |
| regimen de mercado | neutro | 204 | -2.02 EUR | 8% | 44% |
| regimen de mercado | adverso | 176 | -1.08 EUR | 7% | 33% |
| regimen de mercado | favorable | 115 | -3.36 EUR | 3% | 59% |
| catalizador | con catalizador | 17 | -1.74 EUR | 6% | 35% |
| catalizador | sin catalizador | 478 | -2.01 EUR | 7% | 44% |

### Que factor separa mas

Diferencia entre el grupo alto y el bajo. Positivo = mas valor
es mejor. Negativo = el factor esta al reves y penaliza acertar.

| Factor | Bajo | Alto | Diferencia |
|---|---|---|---|
| potencial hasta objetivo | -2.36 | -1.21 | **+1.15 EUR** |
| fuerza relativa | -2.44 | -1.66 | **+0.79 EUR** |
| puesto en el ranking | -2.34 | -1.82 | **+0.52 EUR** |
| dispersion | -2.19 | -1.89 | **+0.30 EUR** |
| RSI | -2.00 | -1.83 | **+0.17 EUR** |
| liquidez | -2.33 | -2.18 | **+0.15 EUR** |
| momentum 30d | -1.98 | -1.90 | **+0.08 EUR** |
| % compra fuerte | -1.69 | -2.33 | **-0.65 EUR** |
| volumen relativo | -1.45 | -2.14 | **-0.70 EUR** |
| volatilidad | -1.37 | -2.19 | **-0.82 EUR** |
| nota global | -1.37 | -2.46 | **-1.09 EUR** |
| distancia max 52s | -1.36 | -2.64 | **-1.28 EUR** |

Los de arriba merecen MAS peso; los de abajo, menos o al reves.
