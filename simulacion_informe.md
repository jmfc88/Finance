# Simulacion en paralelo

Actualizado: 2026-12-22 13:54 · dia 121 de ejecucion
**Revision nº8 disponible.** Pega este informe en el chat para decidir la ponderacion.

- Operaciones cerradas: **494**
- Operaciones abiertas: 65

## Como acabaron

| Estado | Ops | % del total | Media |
|---|---|---|---|
| top | 6 | 1% | +17.71 EUR |
| beneficio | 27 | 5% | +8.71 EUR |
| flojo | 219 | 44% | +1.36 EUR |
| plano | 26 | 5% | -1.72 EUR |
| perdida | 124 | 25% | -7.23 EUR |
| nefasta | 92 | 19% | -7.49 EUR |

## Por tramo del ranking

| Franja | Ops | Media neta | Con 5 EUR+ | Llegaron al suelo | Sesiones |
|---|---|---|---|---|---|---|
| 1-10 | 95 | -2.20% | 5/95 (5%) | 18/95 | 9 |
| 11-20 | 123 | -2.22% | 9/123 (7%) | 22/123 | 9 |
| 21-30 | 276 | -1.84% | 19/276 (7%) | 55/276 | 9 |

## Contra el indice

Lo unico que dice si la seleccion vale. Perder un 2% con el indice
cayendo un 4% es GANARLE al mercado; perderlo con el indice subiendo
un 3% es un desastre. El numero suelto no significa nada.

| Franja | Ops | Operacion | Indice | Diferencia | Ganan al indice |
|---|---|---|---|---|---|
| 1-10 | 50 | -1.88% | -0.49% | **-1.40%** | 17/50 (34%) |
| 11-20 | 73 | -1.24% | -0.65% | **-0.59%** | 36/73 (49%) |
| 21-30 | 184 | -0.44% | -0.73% | **+0.29%** | 97/184 (53%) |

**En conjunto:** -0.87% de media frente a -0.67% del indice, una diferencia de **-0.19%**. 150 de 307 operaciones (49%) batieron a su indice.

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
| escalera + stop vol x4 | -0.60% | 277 | -166.50 EUR | 25/277 | -10.91 EUR |
| escalera + stop vol x2.5 | -1.57% | 314 | -494.25 EUR | 18/314 | -10.63 EUR |
| escalera + stop vol x3 | -1.62% | 309 | -500.19 EUR | 20/309 | -12.76 EUR |
| actual (8% / +5% / 5%) | -1.78% | 150 | -267.01 EUR | 22/150 | -10.00 EUR |
| arranca despues (+8%) | -1.85% | 138 | -255.09 EUR | 22/138 | -10.00 EUR |
| arranca antes (+3%) | -1.90% | 161 | -305.77 EUR | 22/161 | -10.00 EUR |
| LA REAL (escalera 25/08) | -2.00% | 494 | -989.77 EUR | 33/494 | -8.08 EUR |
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
- Aciertos (>= 5 EUR limpios): 33/494 (7%)
- Resultado acumulado ficticio: -989.77 EUR sobre 494 x 100 EUR

## Analisis por factor

Cada factor se parte en tres grupos segun su valor y se compara como
acabaron. Si el grupo ALTO no va mejor que el BAJO, ese factor no
predice; si va peor, esta restando.

| Factor | Grupo | Ops | Media | Buenas | Malas |
|---|---|---|---|---|---|---|
| nota global | bajo | 164 | -1.33 EUR | 7% | 34% |
| nota global | medio | 164 | -2.25 EUR | 7% | 46% |
| nota global | alto | 166 | -2.42 EUR | 6% | 52% |
| puesto en el ranking | bajo | 164 | -2.30 EUR | 6% | 50% |
| puesto en el ranking | medio | 164 | -1.95 EUR | 7% | 43% |
| puesto en el ranking | alto | 166 | -1.76 EUR | 7% | 38% |
| potencial hasta objetivo | bajo | 164 | -2.38 EUR | 6% | 43% |
| potencial hasta objetivo | medio | 164 | -2.38 EUR | 4% | 48% |
| potencial hasta objetivo | alto | 166 | -1.26 EUR | 10% | 40% |
| dispersion | bajo | 164 | -2.20 EUR | 7% | 48% |
| dispersion | medio | 164 | -1.94 EUR | 7% | 43% |
| dispersion | alto | 166 | -1.87 EUR | 6% | 40% |
| % compra fuerte | bajo | 156 | -1.74 EUR | 7% | 40% |
| % compra fuerte | medio | 156 | -1.89 EUR | 8% | 44% |
| % compra fuerte | alto | 156 | -2.36 EUR | 5% | 45% |
| momentum 30d | bajo | 164 | -1.96 EUR | 7% | 44% |
| momentum 30d | medio | 164 | -2.11 EUR | 9% | 46% |
| momentum 30d | alto | 166 | -1.94 EUR | 4% | 42% |
| fuerza relativa | bajo | 164 | -2.46 EUR | 6% | 50% |
| fuerza relativa | medio | 164 | -1.92 EUR | 9% | 43% |
| fuerza relativa | alto | 166 | -1.64 EUR | 5% | 38% |
| RSI | bajo | 164 | -1.97 EUR | 7% | 46% |
| RSI | medio | 164 | -2.12 EUR | 9% | 48% |
| RSI | alto | 166 | -1.93 EUR | 4% | 38% |
| volumen relativo | bajo | 159 | -1.45 EUR | 11% | 42% |
| volumen relativo | medio | 159 | -2.29 EUR | 3% | 43% |
| volumen relativo | alto | 159 | -2.16 EUR | 6% | 43% |
| volatilidad | bajo | 159 | -1.37 EUR | 8% | 36% |
| volatilidad | medio | 159 | -2.32 EUR | 6% | 45% |
| volatilidad | alto | 159 | -2.21 EUR | 6% | 47% |
| liquidez | bajo | 159 | -2.33 EUR | 6% | 46% |
| liquidez | medio | 159 | -1.36 EUR | 9% | 40% |
| liquidez | alto | 159 | -2.20 EUR | 6% | 42% |
| distancia max 52s | bajo | 159 | -1.31 EUR | 9% | 40% |
| distancia max 52s | medio | 159 | -1.93 EUR | 6% | 42% |
| distancia max 52s | alto | 159 | -2.66 EUR | 5% | 45% |
| consenso | buy | 353 | -2.17 EUR | 6% | 43% |
| consenso | strong_buy | 141 | -1.60 EUR | 8% | 45% |
| tendencia tecnica | alcista | 248 | -2.31 EUR | 6% | 44% |
| tendencia tecnica | mixta | 140 | -2.07 EUR | 6% | 46% |
| tendencia tecnica | bajista | 106 | -1.21 EUR | 9% | 40% |
| tendencia analistas | mejorando | 221 | -1.93 EUR | 7% | 44% |
| tendencia analistas | estable | 170 | -2.58 EUR | 6% | 49% |
| tendencia analistas | empeorando | 19 | -1.66 EUR | 11% | 47% |
| regimen de mercado | neutro | 204 | -2.02 EUR | 8% | 44% |
| regimen de mercado | adverso | 175 | -1.09 EUR | 7% | 33% |
| regimen de mercado | favorable | 115 | -3.36 EUR | 3% | 59% |
| catalizador | con catalizador | 17 | -1.74 EUR | 6% | 35% |
| catalizador | sin catalizador | 477 | -2.01 EUR | 7% | 44% |

### Que factor separa mas

Diferencia entre el grupo alto y el bajo. Positivo = mas valor
es mejor. Negativo = el factor esta al reves y penaliza acertar.

| Factor | Bajo | Alto | Diferencia |
|---|---|---|---|
| potencial hasta objetivo | -2.38 | -1.26 | **+1.12 EUR** |
| fuerza relativa | -2.46 | -1.64 | **+0.82 EUR** |
| puesto en el ranking | -2.30 | -1.76 | **+0.54 EUR** |
| dispersion | -2.20 | -1.87 | **+0.33 EUR** |
| liquidez | -2.33 | -2.20 | **+0.13 EUR** |
| RSI | -1.97 | -1.93 | **+0.04 EUR** |
| momentum 30d | -1.96 | -1.94 | **+0.03 EUR** |
| % compra fuerte | -1.74 | -2.36 | **-0.61 EUR** |
| volumen relativo | -1.45 | -2.16 | **-0.72 EUR** |
| volatilidad | -1.37 | -2.21 | **-0.84 EUR** |
| nota global | -1.33 | -2.42 | **-1.09 EUR** |
| distancia max 52s | -1.31 | -2.66 | **-1.35 EUR** |

Los de arriba merecen MAS peso; los de abajo, menos o al reves.
