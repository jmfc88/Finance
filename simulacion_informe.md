# Simulacion en paralelo

Actualizado: 2026-12-10 15:21 · dia 109 de ejecucion
Proxima revision de ponderacion en 11 dias.

- Operaciones cerradas: **446**
- Operaciones abiertas: 65

## Como acabaron

| Estado | Ops | % del total | Media |
|---|---|---|---|
| top | 4 | 1% | +16.71 EUR |
| beneficio | 20 | 4% | +8.59 EUR |
| flojo | 201 | 45% | +1.36 EUR |
| plano | 24 | 5% | -1.72 EUR |
| perdida | 107 | 24% | -7.29 EUR |
| nefasta | 90 | 20% | -7.47 EUR |

## Por tramo del ranking

| Franja | Ops | Media neta | Con 5 EUR+ | Llegaron al suelo | Sesiones |
|---|---|---|---|---|---|---|
| 1-10 | 86 | -2.07% | 5/86 (6%) | 16/86 | 9 |
| 11-20 | 116 | -2.14% | 9/116 (8%) | 21/116 | 9 |
| 21-30 | 244 | -2.27% | 10/244 (4%) | 42/244 | 9 |

## Contra el indice

Lo unico que dice si la seleccion vale. Perder un 2% con el indice
cayendo un 4% es GANARLE al mercado; perderlo con el indice subiendo
un 3% es un desastre. El numero suelto no significa nada.

| Franja | Ops | Operacion | Indice | Diferencia | Ganan al indice |
|---|---|---|---|---|---|
| 1-10 | 41 | -1.54% | -0.38% | **-1.16%** | 14/41 (34%) |
| 11-20 | 66 | -1.00% | -0.55% | **-0.45%** | 34/66 (52%) |
| 21-30 | 152 | -0.85% | -0.31% | **-0.54%** | 75/152 (49%) |

**En conjunto:** -1.00% de media frente a -0.38% del indice, una diferencia de **-0.61%**. 123 de 259 operaciones (47%) batieron a su indice.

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
| escalera + stop vol x2.5 | -1.64% | 266 | -436.18 EUR | 14/266 | -10.63 EUR |
| escalera + stop vol x3 | -1.75% | 261 | -455.48 EUR | 14/261 | -12.76 EUR |
| LA REAL (escalera 25/08) | -2.20% | 446 | -981.61 EUR | 24/446 | -8.08 EUR |
| actual (8% / +5% / 5%) | -2.48% | 132 | -326.74 EUR | 16/132 | -10.00 EUR |
| arranca antes (+3%) | -2.55% | 142 | -361.69 EUR | 16/142 | -10.00 EUR |
| arranca despues (+8%) | -2.60% | 122 | -316.66 EUR | 16/122 | -10.00 EUR |
| trailing suelto (7%) | -3.02% | 120 | -361.82 EUR | 15/120 | -10.00 EUR |
| sin trailing, solo stop | -3.31% | 113 | -374.02 EUR | 13/113 | -10.00 EUR |
| stop corto (5%) | -4.65% | 272 | -1265.65 EUR | 14/272 | -7.00 EUR |

**Como leerlo:** se ordena por MEDIA por operacion, que es lo unico
comparable: cada regla cierra un numero distinto de operaciones, asi
que la que mas aguanta acumula menos total aunque sea mejor. La
columna `Ops` dice sobre cuantas se calcula cada fila. Mira tambien
`Peor`: una regla que gana mas pero con caidas grandes puede no
compensar.

## Conjunto

- Media neta: **-2.20%**
- Aciertos (>= 5 EUR limpios): 24/446 (5%)
- Resultado acumulado ficticio: -981.61 EUR sobre 446 x 100 EUR

## Analisis por factor

Cada factor se parte en tres grupos segun su valor y se compara como
acabaron. Si el grupo ALTO no va mejor que el BAJO, ese factor no
predice; si va peor, esta restando.

| Factor | Grupo | Ops | Media | Buenas | Malas |
|---|---|---|---|---|---|---|
| nota global | bajo | 148 | -1.56 EUR | 4% | 33% |
| nota global | medio | 148 | -2.62 EUR | 5% | 47% |
| nota global | alto | 150 | -2.42 EUR | 7% | 52% |
| puesto en el ranking | bajo | 148 | -2.05 EUR | 7% | 47% |
| puesto en el ranking | medio | 148 | -2.44 EUR | 5% | 46% |
| puesto en el ranking | alto | 150 | -2.11 EUR | 4% | 39% |
| potencial hasta objetivo | bajo | 148 | -2.57 EUR | 5% | 45% |
| potencial hasta objetivo | medio | 148 | -2.46 EUR | 3% | 46% |
| potencial hasta objetivo | alto | 150 | -1.58 EUR | 8% | 42% |
| dispersion | bajo | 148 | -2.07 EUR | 6% | 46% |
| dispersion | medio | 148 | -2.60 EUR | 5% | 46% |
| dispersion | alto | 150 | -1.94 EUR | 5% | 41% |
| % compra fuerte | bajo | 140 | -2.42 EUR | 4% | 44% |
| % compra fuerte | medio | 140 | -1.83 EUR | 7% | 43% |
| % compra fuerte | alto | 140 | -2.37 EUR | 5% | 44% |
| momentum 30d | bajo | 148 | -2.06 EUR | 6% | 44% |
| momentum 30d | medio | 148 | -2.27 EUR | 7% | 46% |
| momentum 30d | alto | 150 | -2.28 EUR | 3% | 43% |
| fuerza relativa | bajo | 148 | -2.57 EUR | 6% | 51% |
| fuerza relativa | medio | 148 | -1.93 EUR | 7% | 43% |
| fuerza relativa | alto | 150 | -2.11 EUR | 3% | 39% |
| RSI | bajo | 148 | -2.20 EUR | 6% | 47% |
| RSI | medio | 148 | -2.28 EUR | 7% | 47% |
| RSI | alto | 150 | -2.12 EUR | 3% | 39% |
| volumen relativo | bajo | 143 | -1.75 EUR | 9% | 43% |
| volumen relativo | medio | 143 | -2.17 EUR | 3% | 41% |
| volumen relativo | alto | 143 | -2.58 EUR | 4% | 45% |
| volatilidad | bajo | 143 | -1.56 EUR | 6% | 36% |
| volatilidad | medio | 143 | -2.21 EUR | 6% | 44% |
| volatilidad | alto | 143 | -2.73 EUR | 3% | 49% |
| liquidez | bajo | 143 | -2.36 EUR | 6% | 46% |
| liquidez | medio | 143 | -2.12 EUR | 4% | 42% |
| liquidez | alto | 143 | -2.02 EUR | 6% | 41% |
| distancia max 52s | bajo | 143 | -1.65 EUR | 7% | 40% |
| distancia max 52s | medio | 143 | -2.00 EUR | 5% | 42% |
| distancia max 52s | alto | 143 | -2.85 EUR | 4% | 47% |
| consenso | buy | 320 | -2.20 EUR | 5% | 43% |
| consenso | strong_buy | 126 | -2.21 EUR | 6% | 48% |
| tendencia tecnica | alcista | 224 | -2.53 EUR | 4% | 46% |
| tendencia tecnica | mixta | 126 | -2.36 EUR | 5% | 47% |
| tendencia tecnica | bajista | 96 | -1.23 EUR | 8% | 38% |
| tendencia analistas | mejorando | 200 | -2.17 EUR | 6% | 44% |
| tendencia analistas | estable | 152 | -2.61 EUR | 6% | 49% |
| tendencia analistas | empeorando | 18 | -2.35 EUR | 6% | 50% |
| regimen de mercado | neutro | 187 | -1.99 EUR | 8% | 44% |
| regimen de mercado | adverso | 144 | -1.55 EUR | 3% | 33% |
| regimen de mercado | favorable | 115 | -3.36 EUR | 3% | 59% |
| catalizador | con catalizador | 17 | -1.74 EUR | 6% | 35% |
| catalizador | sin catalizador | 429 | -2.22 EUR | 5% | 45% |

### Que factor separa mas

Diferencia entre el grupo alto y el bajo. Positivo = mas valor
es mejor. Negativo = el factor esta al reves y penaliza acertar.

| Factor | Bajo | Alto | Diferencia |
|---|---|---|---|
| potencial hasta objetivo | -2.57 | -1.58 | **+0.98 EUR** |
| fuerza relativa | -2.57 | -2.11 | **+0.46 EUR** |
| liquidez | -2.36 | -2.02 | **+0.35 EUR** |
| dispersion | -2.07 | -1.94 | **+0.13 EUR** |
| RSI | -2.20 | -2.12 | **+0.07 EUR** |
| % compra fuerte | -2.42 | -2.37 | **+0.05 EUR** |
| puesto en el ranking | -2.05 | -2.11 | **-0.05 EUR** |
| momentum 30d | -2.06 | -2.28 | **-0.21 EUR** |
| volumen relativo | -1.75 | -2.58 | **-0.82 EUR** |
| nota global | -1.56 | -2.42 | **-0.86 EUR** |
| volatilidad | -1.56 | -2.73 | **-1.16 EUR** |
| distancia max 52s | -1.65 | -2.85 | **-1.19 EUR** |

Los de arriba merecen MAS peso; los de abajo, menos o al reves.
