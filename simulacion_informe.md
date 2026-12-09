# Simulacion en paralelo

Actualizado: 2026-12-09 20:44 · dia 108 de ejecucion
Proxima revision de ponderacion en 12 dias.

- Operaciones cerradas: **443**
- Operaciones abiertas: 67

## Como acabaron

| Estado | Ops | % del total | Media |
|---|---|---|---|
| top | 4 | 1% | +16.71 EUR |
| beneficio | 19 | 4% | +8.43 EUR |
| flojo | 200 | 45% | +1.36 EUR |
| plano | 24 | 5% | -1.72 EUR |
| perdida | 107 | 24% | -7.29 EUR |
| nefasta | 89 | 20% | -7.47 EUR |

## Por tramo del ranking

| Franja | Ops | Media neta | Con 5 EUR+ | Llegaron al suelo | Sesiones |
|---|---|---|---|---|---|---|
| 1-10 | 85 | -2.11% | 5/85 (6%) | 16/85 | 9 |
| 11-20 | 114 | -2.21% | 8/114 (7%) | 20/114 | 9 |
| 21-30 | 244 | -2.27% | 10/244 (4%) | 42/244 | 9 |

## Contra el indice

Lo unico que dice si la seleccion vale. Perder un 2% con el indice
cayendo un 4% es GANARLE al mercado; perderlo con el indice subiendo
un 3% es un desastre. El numero suelto no significa nada.

| Franja | Ops | Operacion | Indice | Diferencia | Ganan al indice |
|---|---|---|---|---|---|
| 1-10 | 40 | -1.60% | -0.37% | **-1.23%** | 13/40 (32%) |
| 11-20 | 64 | -1.09% | -0.47% | **-0.62%** | 33/64 (52%) |
| 21-30 | 152 | -0.85% | -0.31% | **-0.54%** | 75/152 (49%) |

**En conjunto:** -1.03% de media frente a -0.36% del indice, una diferencia de **-0.67%**. 121 de 256 operaciones (47%) batieron a su indice.

La seleccion NO esta aportando: habria salido mejor comprar el
indice. Aqui si toca revisar la ponderacion del scoring.


**Como leerlo:** si la fila `top` no supera claramente a `media` y
`cola`, el score NO esta ordenando bien y hay que revisar los pesos.

## Por motivo de salida

- **plazo maximo**: 72 operaciones, media -0.30%

## Comparacion de reglas de salida

Todas sobre las MISMAS operaciones y los mismos dias.

| Regla | Media | Ops | Total | Aciertos | Peor |
|---|---|---|---|---|---|
| escalera + stop vol x4 | -0.80% | 232 | -184.89 EUR | 17/232 | -10.91 EUR |
| trailing pegado (3%) | -1.15% | 173 | -199.66 EUR | 20/173 | -10.00 EUR |
| escalera + stop vol x2.5 | -1.61% | 263 | -424.07 EUR | 14/263 | -10.63 EUR |
| escalera + stop vol x3 | -1.71% | 258 | -440.76 EUR | 14/258 | -12.76 EUR |
| LA REAL (escalera 25/08) | -2.23% | 443 | -986.14 EUR | 23/443 | -8.08 EUR |
| actual (8% / +5% / 5%) | -2.58% | 131 | -338.35 EUR | 15/131 | -10.00 EUR |
| arranca antes (+3%) | -2.65% | 141 | -373.30 EUR | 15/141 | -10.00 EUR |
| arranca despues (+8%) | -2.71% | 121 | -328.27 EUR | 15/121 | -10.00 EUR |
| trailing suelto (7%) | -3.14% | 119 | -373.43 EUR | 14/119 | -10.00 EUR |
| sin trailing, solo stop | -3.44% | 112 | -385.63 EUR | 12/112 | -10.00 EUR |
| stop corto (5%) | -4.64% | 270 | -1251.65 EUR | 14/270 | -7.00 EUR |

**Como leerlo:** se ordena por MEDIA por operacion, que es lo unico
comparable: cada regla cierra un numero distinto de operaciones, asi
que la que mas aguanta acumula menos total aunque sea mejor. La
columna `Ops` dice sobre cuantas se calcula cada fila. Mira tambien
`Peor`: una regla que gana mas pero con caidas grandes puede no
compensar.

## Conjunto

- Media neta: **-2.23%**
- Aciertos (>= 5 EUR limpios): 23/443 (5%)
- Resultado acumulado ficticio: -986.14 EUR sobre 443 x 100 EUR

## Analisis por factor

Cada factor se parte en tres grupos segun su valor y se compara como
acabaron. Si el grupo ALTO no va mejor que el BAJO, ese factor no
predice; si va peor, esta restando.

| Factor | Grupo | Ops | Media | Buenas | Malas |
|---|---|---|---|---|---|---|
| nota global | bajo | 147 | -1.52 EUR | 4% | 33% |
| nota global | medio | 147 | -2.72 EUR | 5% | 48% |
| nota global | alto | 149 | -2.44 EUR | 7% | 52% |
| puesto en el ranking | bajo | 147 | -2.07 EUR | 7% | 48% |
| puesto en el ranking | medio | 147 | -2.54 EUR | 5% | 46% |
| puesto en el ranking | alto | 149 | -2.07 EUR | 4% | 39% |
| potencial hasta objetivo | bajo | 147 | -2.53 EUR | 5% | 44% |
| potencial hasta objetivo | medio | 147 | -2.48 EUR | 3% | 46% |
| potencial hasta objetivo | alto | 149 | -1.67 EUR | 7% | 42% |
| dispersion | bajo | 147 | -2.09 EUR | 6% | 46% |
| dispersion | medio | 147 | -2.69 EUR | 4% | 46% |
| dispersion | alto | 149 | -1.90 EUR | 5% | 40% |
| % compra fuerte | bajo | 139 | -2.38 EUR | 4% | 43% |
| % compra fuerte | medio | 139 | -1.85 EUR | 7% | 43% |
| % compra fuerte | alto | 140 | -2.45 EUR | 4% | 44% |
| momentum 30d | bajo | 147 | -2.05 EUR | 6% | 44% |
| momentum 30d | medio | 147 | -2.19 EUR | 7% | 45% |
| momentum 30d | alto | 149 | -2.43 EUR | 2% | 44% |
| fuerza relativa | bajo | 147 | -2.59 EUR | 6% | 51% |
| fuerza relativa | medio | 147 | -1.96 EUR | 7% | 42% |
| fuerza relativa | alto | 149 | -2.13 EUR | 3% | 40% |
| RSI | bajo | 147 | -2.16 EUR | 6% | 46% |
| RSI | medio | 147 | -2.44 EUR | 7% | 48% |
| RSI | alto | 149 | -2.08 EUR | 3% | 39% |
| volumen relativo | bajo | 142 | -1.71 EUR | 9% | 43% |
| volumen relativo | medio | 142 | -2.19 EUR | 3% | 41% |
| volumen relativo | alto | 142 | -2.68 EUR | 4% | 45% |
| volatilidad | bajo | 142 | -1.58 EUR | 6% | 36% |
| volatilidad | medio | 142 | -2.14 EUR | 6% | 43% |
| volatilidad | alto | 142 | -2.86 EUR | 3% | 50% |
| liquidez | bajo | 142 | -2.39 EUR | 6% | 46% |
| liquidez | medio | 142 | -2.08 EUR | 4% | 42% |
| liquidez | alto | 142 | -2.11 EUR | 6% | 41% |
| distancia max 52s | bajo | 142 | -1.75 EUR | 6% | 40% |
| distancia max 52s | medio | 142 | -1.96 EUR | 5% | 42% |
| distancia max 52s | alto | 142 | -2.87 EUR | 4% | 47% |
| consenso | buy | 318 | -2.22 EUR | 5% | 43% |
| consenso | strong_buy | 125 | -2.24 EUR | 6% | 48% |
| tendencia tecnica | alcista | 222 | -2.52 EUR | 5% | 45% |
| tendencia tecnica | mixta | 125 | -2.47 EUR | 4% | 47% |
| tendencia tecnica | bajista | 96 | -1.23 EUR | 8% | 38% |
| tendencia analistas | mejorando | 199 | -2.24 EUR | 5% | 45% |
| tendencia analistas | estable | 151 | -2.58 EUR | 6% | 48% |
| tendencia analistas | empeorando | 18 | -2.35 EUR | 6% | 50% |
| regimen de mercado | neutro | 186 | -2.01 EUR | 8% | 44% |
| regimen de mercado | adverso | 142 | -1.59 EUR | 3% | 32% |
| regimen de mercado | favorable | 115 | -3.36 EUR | 3% | 59% |
| catalizador | con catalizador | 17 | -1.74 EUR | 6% | 35% |
| catalizador | sin catalizador | 426 | -2.25 EUR | 5% | 45% |

### Que factor separa mas

Diferencia entre el grupo alto y el bajo. Positivo = mas valor
es mejor. Negativo = el factor esta al reves y penaliza acertar.

| Factor | Bajo | Alto | Diferencia |
|---|---|---|---|
| potencial hasta objetivo | -2.53 | -1.67 | **+0.86 EUR** |
| fuerza relativa | -2.59 | -2.13 | **+0.46 EUR** |
| liquidez | -2.39 | -2.11 | **+0.27 EUR** |
| dispersion | -2.09 | -1.90 | **+0.19 EUR** |
| RSI | -2.16 | -2.08 | **+0.07 EUR** |
| puesto en el ranking | -2.07 | -2.07 | **+0.01 EUR** |
| % compra fuerte | -2.38 | -2.45 | **-0.07 EUR** |
| momentum 30d | -2.05 | -2.43 | **-0.37 EUR** |
| nota global | -1.52 | -2.44 | **-0.92 EUR** |
| volumen relativo | -1.71 | -2.68 | **-0.97 EUR** |
| distancia max 52s | -1.75 | -2.87 | **-1.13 EUR** |
| volatilidad | -1.58 | -2.86 | **-1.27 EUR** |

Los de arriba merecen MAS peso; los de abajo, menos o al reves.
