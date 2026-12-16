# Simulacion en paralelo

Actualizado: 2026-12-16 19:28 · dia 115 de ejecucion
Proxima revision de ponderacion en 5 dias.

- Operaciones cerradas: **487**
- Operaciones abiertas: 54

## Como acabaron

| Estado | Ops | % del total | Media |
|---|---|---|---|
| top | 6 | 1% | +17.71 EUR |
| beneficio | 26 | 5% | +8.67 EUR |
| flojo | 217 | 45% | +1.37 EUR |
| plano | 26 | 5% | -1.72 EUR |
| perdida | 120 | 25% | -7.31 EUR |
| nefasta | 92 | 19% | -7.49 EUR |

## Por tramo del ranking

| Franja | Ops | Media neta | Con 5 EUR+ | Llegaron al suelo | Sesiones |
|---|---|---|---|---|---|---|
| 1-10 | 92 | -2.11% | 5/92 (5%) | 18/92 | 9 |
| 11-20 | 121 | -2.24% | 9/121 (7%) | 22/121 | 9 |
| 21-30 | 274 | -1.89% | 18/274 (7%) | 54/274 | 9 |

## Contra el indice

Lo unico que dice si la seleccion vale. Perder un 2% con el indice
cayendo un 4% es GANARLE al mercado; perderlo con el indice subiendo
un 3% es un desastre. El numero suelto no significa nada.

| Franja | Ops | Operacion | Indice | Diferencia | Ganan al indice |
|---|---|---|---|---|---|
| 1-10 | 47 | -1.68% | -0.49% | **-1.19%** | 17/47 (36%) |
| 11-20 | 71 | -1.25% | -0.69% | **-0.56%** | 36/71 (51%) |
| 21-30 | 182 | -0.51% | -0.76% | **+0.26%** | 96/182 (53%) |

**En conjunto:** -0.86% de media frente a -0.70% del indice, una diferencia de **-0.16%**. 149 de 300 operaciones (50%) batieron a su indice.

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
| escalera + stop vol x4 | -0.54% | 270 | -144.93 EUR | 25/270 | -10.91 EUR |
| trailing pegado (3%) | -0.55% | 193 | -106.56 EUR | 28/193 | -10.00 EUR |
| escalera + stop vol x2.5 | -1.55% | 307 | -475.44 EUR | 18/307 | -10.63 EUR |
| escalera + stop vol x3 | -1.59% | 302 | -479.88 EUR | 20/302 | -12.76 EUR |
| actual (8% / +5% / 5%) | -1.82% | 146 | -266.26 EUR | 21/146 | -10.00 EUR |
| arranca despues (+8%) | -1.90% | 134 | -254.34 EUR | 21/134 | -10.00 EUR |
| arranca antes (+3%) | -1.94% | 157 | -305.02 EUR | 21/157 | -10.00 EUR |
| LA REAL (escalera 25/08) | -2.02% | 487 | -982.94 EUR | 32/487 | -8.08 EUR |
| trailing suelto (7%) | -2.42% | 130 | -314.93 EUR | 19/130 | -10.00 EUR |
| sin trailing, solo stop | -2.72% | 122 | -332.30 EUR | 16/122 | -10.00 EUR |
| stop corto (5%) | -4.41% | 300 | -1324.36 EUR | 18/300 | -7.00 EUR |

**Como leerlo:** se ordena por MEDIA por operacion, que es lo unico
comparable: cada regla cierra un numero distinto de operaciones, asi
que la que mas aguanta acumula menos total aunque sea mejor. La
columna `Ops` dice sobre cuantas se calcula cada fila. Mira tambien
`Peor`: una regla que gana mas pero con caidas grandes puede no
compensar.

## Conjunto

- Media neta: **-2.02%**
- Aciertos (>= 5 EUR limpios): 32/487 (7%)
- Resultado acumulado ficticio: -982.94 EUR sobre 487 x 100 EUR

## Analisis por factor

Cada factor se parte en tres grupos segun su valor y se compara como
acabaron. Si el grupo ALTO no va mejor que el BAJO, ese factor no
predice; si va peor, esta restando.

| Factor | Grupo | Ops | Media | Buenas | Malas |
|---|---|---|---|---|---|---|
| nota global | bajo | 162 | -1.36 EUR | 7% | 33% |
| nota global | medio | 162 | -2.32 EUR | 7% | 46% |
| nota global | alto | 163 | -2.37 EUR | 6% | 51% |
| puesto en el ranking | bajo | 162 | -2.31 EUR | 6% | 49% |
| puesto en el ranking | medio | 162 | -1.88 EUR | 7% | 43% |
| puesto en el ranking | alto | 163 | -1.87 EUR | 6% | 39% |
| potencial hasta objetivo | bajo | 162 | -2.37 EUR | 6% | 43% |
| potencial hasta objetivo | medio | 162 | -2.51 EUR | 4% | 48% |
| potencial hasta objetivo | alto | 163 | -1.19 EUR | 10% | 40% |
| dispersion | bajo | 162 | -2.15 EUR | 7% | 48% |
| dispersion | medio | 162 | -2.01 EUR | 7% | 43% |
| dispersion | alto | 163 | -1.89 EUR | 6% | 40% |
| % compra fuerte | bajo | 153 | -1.80 EUR | 7% | 41% |
| % compra fuerte | medio | 153 | -1.95 EUR | 8% | 45% |
| % compra fuerte | alto | 155 | -2.29 EUR | 5% | 43% |
| momentum 30d | bajo | 162 | -1.97 EUR | 7% | 44% |
| momentum 30d | medio | 162 | -2.06 EUR | 9% | 45% |
| momentum 30d | alto | 163 | -2.02 EUR | 4% | 42% |
| fuerza relativa | bajo | 162 | -2.47 EUR | 6% | 50% |
| fuerza relativa | medio | 162 | -1.87 EUR | 9% | 43% |
| fuerza relativa | alto | 163 | -1.71 EUR | 4% | 38% |
| RSI | bajo | 162 | -2.00 EUR | 7% | 46% |
| RSI | medio | 162 | -2.02 EUR | 9% | 46% |
| RSI | alto | 163 | -2.03 EUR | 3% | 39% |
| volumen relativo | bajo | 156 | -1.53 EUR | 11% | 42% |
| volumen relativo | medio | 156 | -2.29 EUR | 3% | 42% |
| volumen relativo | alto | 158 | -2.12 EUR | 6% | 42% |
| volatilidad | bajo | 156 | -1.41 EUR | 7% | 35% |
| volatilidad | medio | 156 | -2.27 EUR | 6% | 44% |
| volatilidad | alto | 158 | -2.25 EUR | 6% | 47% |
| liquidez | bajo | 156 | -2.31 EUR | 6% | 46% |
| liquidez | medio | 156 | -1.37 EUR | 8% | 39% |
| liquidez | alto | 158 | -2.25 EUR | 6% | 42% |
| distancia max 52s | bajo | 156 | -1.38 EUR | 9% | 40% |
| distancia max 52s | medio | 156 | -1.93 EUR | 6% | 42% |
| distancia max 52s | alto | 158 | -2.63 EUR | 5% | 45% |
| consenso | buy | 348 | -2.21 EUR | 6% | 43% |
| consenso | strong_buy | 139 | -1.54 EUR | 8% | 45% |
| tendencia tecnica | alcista | 246 | -2.28 EUR | 6% | 44% |
| tendencia tecnica | mixta | 137 | -2.20 EUR | 6% | 47% |
| tendencia tecnica | bajista | 104 | -1.17 EUR | 10% | 38% |
| tendencia analistas | mejorando | 215 | -1.99 EUR | 7% | 44% |
| tendencia analistas | estable | 169 | -2.55 EUR | 7% | 49% |
| tendencia analistas | empeorando | 19 | -1.66 EUR | 11% | 47% |
| regimen de mercado | neutro | 202 | -1.98 EUR | 8% | 44% |
| regimen de mercado | adverso | 170 | -1.15 EUR | 7% | 33% |
| regimen de mercado | favorable | 115 | -3.36 EUR | 3% | 59% |
| catalizador | con catalizador | 17 | -1.74 EUR | 6% | 35% |
| catalizador | sin catalizador | 470 | -2.03 EUR | 7% | 44% |

### Que factor separa mas

Diferencia entre el grupo alto y el bajo. Positivo = mas valor
es mejor. Negativo = el factor esta al reves y penaliza acertar.

| Factor | Bajo | Alto | Diferencia |
|---|---|---|---|
| potencial hasta objetivo | -2.37 | -1.19 | **+1.18 EUR** |
| fuerza relativa | -2.47 | -1.71 | **+0.76 EUR** |
| puesto en el ranking | -2.31 | -1.87 | **+0.45 EUR** |
| dispersion | -2.15 | -1.89 | **+0.26 EUR** |
| liquidez | -2.31 | -2.25 | **+0.06 EUR** |
| RSI | -2.00 | -2.03 | **-0.03 EUR** |
| momentum 30d | -1.97 | -2.02 | **-0.04 EUR** |
| % compra fuerte | -1.80 | -2.29 | **-0.49 EUR** |
| volumen relativo | -1.53 | -2.12 | **-0.60 EUR** |
| volatilidad | -1.41 | -2.25 | **-0.84 EUR** |
| nota global | -1.36 | -2.37 | **-1.02 EUR** |
| distancia max 52s | -1.38 | -2.63 | **-1.25 EUR** |

Los de arriba merecen MAS peso; los de abajo, menos o al reves.
