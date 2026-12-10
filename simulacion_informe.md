# Simulacion en paralelo

Actualizado: 2026-12-10 09:40 · dia 109 de ejecucion
Proxima revision de ponderacion en 11 dias.

- Operaciones cerradas: **445**
- Operaciones abiertas: 65

## Como acabaron

| Estado | Ops | % del total | Media |
|---|---|---|---|
| top | 4 | 1% | +16.71 EUR |
| beneficio | 20 | 4% | +8.59 EUR |
| flojo | 201 | 45% | +1.36 EUR |
| plano | 24 | 5% | -1.72 EUR |
| perdida | 107 | 24% | -7.29 EUR |
| nefasta | 89 | 20% | -7.47 EUR |

## Por tramo del ranking

| Franja | Ops | Media neta | Con 5 EUR+ | Llegaron al suelo | Sesiones |
|---|---|---|---|---|---|---|
| 1-10 | 86 | -2.07% | 5/86 (6%) | 16/86 | 9 |
| 11-20 | 115 | -2.09% | 9/115 (8%) | 21/115 | 9 |
| 21-30 | 244 | -2.27% | 10/244 (4%) | 42/244 | 9 |

## Contra el indice

Lo unico que dice si la seleccion vale. Perder un 2% con el indice
cayendo un 4% es GANARLE al mercado; perderlo con el indice subiendo
un 3% es un desastre. El numero suelto no significa nada.

| Franja | Ops | Operacion | Indice | Diferencia | Ganan al indice |
|---|---|---|---|---|---|
| 1-10 | 41 | -1.54% | -0.38% | **-1.16%** | 14/41 (34%) |
| 11-20 | 65 | -0.90% | -0.51% | **-0.38%** | 34/65 (52%) |
| 21-30 | 152 | -0.85% | -0.31% | **-0.54%** | 75/152 (49%) |

**En conjunto:** -0.97% de media frente a -0.37% del indice, una diferencia de **-0.60%**. 123 de 258 operaciones (48%) batieron a su indice.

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
| escalera + stop vol x4 | -0.74% | 234 | -172.28 EUR | 18/234 | -10.91 EUR |
| trailing pegado (3%) | -1.08% | 174 | -188.05 EUR | 21/174 | -10.00 EUR |
| escalera + stop vol x2.5 | -1.62% | 265 | -429.03 EUR | 14/265 | -10.63 EUR |
| escalera + stop vol x3 | -1.72% | 260 | -446.91 EUR | 14/260 | -12.76 EUR |
| LA REAL (escalera 25/08) | -2.19% | 445 | -973.53 EUR | 24/445 | -8.08 EUR |
| actual (8% / +5% / 5%) | -2.48% | 132 | -326.74 EUR | 16/132 | -10.00 EUR |
| arranca antes (+3%) | -2.55% | 142 | -361.69 EUR | 16/142 | -10.00 EUR |
| arranca despues (+8%) | -2.60% | 122 | -316.66 EUR | 16/122 | -10.00 EUR |
| trailing suelto (7%) | -3.02% | 120 | -361.82 EUR | 15/120 | -10.00 EUR |
| sin trailing, solo stop | -3.31% | 113 | -374.02 EUR | 13/113 | -10.00 EUR |
| stop corto (5%) | -4.64% | 271 | -1258.65 EUR | 14/271 | -7.00 EUR |

**Como leerlo:** se ordena por MEDIA por operacion, que es lo unico
comparable: cada regla cierra un numero distinto de operaciones, asi
que la que mas aguanta acumula menos total aunque sea mejor. La
columna `Ops` dice sobre cuantas se calcula cada fila. Mira tambien
`Peor`: una regla que gana mas pero con caidas grandes puede no
compensar.

## Conjunto

- Media neta: **-2.19%**
- Aciertos (>= 5 EUR limpios): 24/445 (5%)
- Resultado acumulado ficticio: -973.53 EUR sobre 445 x 100 EUR

## Analisis por factor

Cada factor se parte en tres grupos segun su valor y se compara como
acabaron. Si el grupo ALTO no va mejor que el BAJO, ese factor no
predice; si va peor, esta restando.

| Factor | Grupo | Ops | Media | Buenas | Malas |
|---|---|---|---|---|---|---|
| nota global | bajo | 148 | -1.50 EUR | 4% | 32% |
| nota global | medio | 148 | -2.62 EUR | 5% | 47% |
| nota global | alto | 149 | -2.44 EUR | 7% | 52% |
| puesto en el ranking | bajo | 148 | -2.05 EUR | 7% | 47% |
| puesto en el ranking | medio | 148 | -2.44 EUR | 5% | 46% |
| puesto en el ranking | alto | 149 | -2.07 EUR | 4% | 39% |
| potencial hasta objetivo | bajo | 148 | -2.51 EUR | 5% | 44% |
| potencial hasta objetivo | medio | 148 | -2.52 EUR | 3% | 47% |
| potencial hasta objetivo | alto | 149 | -1.54 EUR | 8% | 42% |
| dispersion | bajo | 148 | -2.07 EUR | 6% | 46% |
| dispersion | medio | 148 | -2.60 EUR | 5% | 46% |
| dispersion | alto | 149 | -1.90 EUR | 5% | 40% |
| % compra fuerte | bajo | 139 | -2.38 EUR | 4% | 43% |
| % compra fuerte | medio | 139 | -1.85 EUR | 7% | 43% |
| % compra fuerte | alto | 141 | -2.35 EUR | 5% | 44% |
| momentum 30d | bajo | 148 | -2.06 EUR | 6% | 44% |
| momentum 30d | medio | 148 | -2.27 EUR | 7% | 46% |
| momentum 30d | alto | 149 | -2.24 EUR | 3% | 42% |
| fuerza relativa | bajo | 148 | -2.57 EUR | 6% | 51% |
| fuerza relativa | medio | 148 | -1.87 EUR | 7% | 42% |
| fuerza relativa | alto | 149 | -2.13 EUR | 3% | 40% |
| RSI | bajo | 148 | -2.20 EUR | 6% | 47% |
| RSI | medio | 148 | -2.28 EUR | 7% | 47% |
| RSI | alto | 149 | -2.08 EUR | 3% | 39% |
| volumen relativo | bajo | 142 | -1.71 EUR | 9% | 43% |
| volumen relativo | medio | 142 | -2.19 EUR | 3% | 41% |
| volumen relativo | alto | 144 | -2.55 EUR | 4% | 44% |
| volatilidad | bajo | 142 | -1.58 EUR | 6% | 36% |
| volatilidad | medio | 142 | -2.14 EUR | 6% | 43% |
| volatilidad | alto | 144 | -2.73 EUR | 3% | 49% |
| liquidez | bajo | 142 | -2.44 EUR | 5% | 46% |
| liquidez | medio | 142 | -1.95 EUR | 5% | 41% |
| liquidez | alto | 144 | -2.06 EUR | 6% | 41% |
| distancia max 52s | bajo | 142 | -1.61 EUR | 7% | 39% |
| distancia max 52s | medio | 142 | -2.02 EUR | 5% | 42% |
| distancia max 52s | alto | 144 | -2.82 EUR | 4% | 47% |
| consenso | buy | 319 | -2.18 EUR | 5% | 43% |
| consenso | strong_buy | 126 | -2.21 EUR | 6% | 48% |
| tendencia tecnica | alcista | 223 | -2.50 EUR | 4% | 45% |
| tendencia tecnica | mixta | 126 | -2.36 EUR | 5% | 47% |
| tendencia tecnica | bajista | 96 | -1.23 EUR | 8% | 38% |
| tendencia analistas | mejorando | 200 | -2.17 EUR | 6% | 44% |
| tendencia analistas | estable | 151 | -2.58 EUR | 6% | 48% |
| tendencia analistas | empeorando | 18 | -2.35 EUR | 6% | 50% |
| regimen de mercado | neutro | 187 | -1.99 EUR | 8% | 44% |
| regimen de mercado | adverso | 143 | -1.50 EUR | 3% | 32% |
| regimen de mercado | favorable | 115 | -3.36 EUR | 3% | 59% |
| catalizador | con catalizador | 17 | -1.74 EUR | 6% | 35% |
| catalizador | sin catalizador | 428 | -2.21 EUR | 5% | 44% |

### Que factor separa mas

Diferencia entre el grupo alto y el bajo. Positivo = mas valor
es mejor. Negativo = el factor esta al reves y penaliza acertar.

| Factor | Bajo | Alto | Diferencia |
|---|---|---|---|
| potencial hasta objetivo | -2.51 | -1.54 | **+0.97 EUR** |
| fuerza relativa | -2.57 | -2.13 | **+0.44 EUR** |
| liquidez | -2.44 | -2.06 | **+0.39 EUR** |
| dispersion | -2.07 | -1.90 | **+0.17 EUR** |
| RSI | -2.20 | -2.08 | **+0.11 EUR** |
| % compra fuerte | -2.38 | -2.35 | **+0.03 EUR** |
| puesto en el ranking | -2.05 | -2.07 | **-0.01 EUR** |
| momentum 30d | -2.06 | -2.24 | **-0.18 EUR** |
| volumen relativo | -1.71 | -2.55 | **-0.84 EUR** |
| nota global | -1.50 | -2.44 | **-0.94 EUR** |
| volatilidad | -1.58 | -2.73 | **-1.15 EUR** |
| distancia max 52s | -1.61 | -2.82 | **-1.21 EUR** |

Los de arriba merecen MAS peso; los de abajo, menos o al reves.
