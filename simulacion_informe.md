# Simulacion en paralelo

Actualizado: 2026-12-29 14:56 · dia 128 de ejecucion
Proxima revision de ponderacion en 7 dias.

- Operaciones cerradas: **501**
- Operaciones abiertas: 68

## Como acabaron

| Estado | Ops | % del total | Media |
|---|---|---|---|
| top | 6 | 1% | +17.71 EUR |
| beneficio | 28 | 6% | +8.73 EUR |
| flojo | 223 | 45% | +1.35 EUR |
| plano | 28 | 6% | -1.61 EUR |
| perdida | 124 | 25% | -7.23 EUR |
| nefasta | 92 | 18% | -7.49 EUR |

## Por tramo del ranking

| Franja | Ops | Media neta | Con 5 EUR+ | Llegaron al suelo | Sesiones |
|---|---|---|---|---|---|---|
| 1-10 | 98 | -2.03% | 6/98 (6%) | 19/98 | 9 |
| 11-20 | 125 | -2.17% | 9/125 (7%) | 22/125 | 9 |
| 21-30 | 278 | -1.83% | 19/278 (7%) | 55/278 | 9 |

## Contra el indice

Lo unico que dice si la seleccion vale. Perder un 2% con el indice
cayendo un 4% es GANARLE al mercado; perderlo con el indice subiendo
un 3% es un desastre. El numero suelto no significa nada.

| Franja | Ops | Operacion | Indice | Diferencia | Ganan al indice |
|---|---|---|---|---|---|
| 1-10 | 53 | -1.59% | -0.29% | **-1.30%** | 18/53 (34%) |
| 11-20 | 75 | -1.18% | -0.58% | **-0.60%** | 36/75 (48%) |
| 21-30 | 186 | -0.44% | -0.69% | **+0.25%** | 97/186 (52%) |

**En conjunto:** -0.81% de media frente a -0.59% del indice, una diferencia de **-0.22%**. 151 de 314 operaciones (48%) batieron a su indice.

La seleccion NO esta aportando: habria salido mejor comprar el
indice. Aqui si toca revisar la ponderacion del scoring.


**Como leerlo:** si la fila `top` no supera claramente a `media` y
`cola`, el score NO esta ordenando bien y hay que revisar los pesos.

## Por motivo de salida

- **plazo maximo**: 89 operaciones, media +0.34%

## Comparacion de reglas de salida

Todas sobre las MISMAS operaciones y los mismos dias.

| Regla | Media | Ops | Total | Aciertos | Peor |
|---|---|---|---|---|---|
| trailing pegado (3%) | -0.50% | 201 | -99.58 EUR | 30/201 | -10.00 EUR |
| escalera + stop vol x4 | -0.57% | 284 | -160.65 EUR | 26/284 | -10.91 EUR |
| escalera + stop vol x2.5 | -1.56% | 321 | -499.67 EUR | 19/321 | -10.63 EUR |
| escalera + stop vol x3 | -1.59% | 316 | -502.69 EUR | 21/316 | -12.76 EUR |
| actual (8% / +5% / 5%) | -1.75% | 153 | -267.16 EUR | 22/153 | -10.00 EUR |
| arranca despues (+8%) | -1.81% | 141 | -255.24 EUR | 22/141 | -10.00 EUR |
| arranca antes (+3%) | -1.89% | 164 | -310.04 EUR | 22/164 | -10.00 EUR |
| LA REAL (escalera 25/08) | -1.95% | 501 | -977.83 EUR | 34/501 | -8.08 EUR |
| trailing suelto (7%) | -2.31% | 137 | -315.83 EUR | 20/137 | -10.00 EUR |
| sin trailing, solo stop | -2.58% | 129 | -333.20 EUR | 17/129 | -10.00 EUR |
| stop corto (5%) | -4.33% | 308 | -1332.26 EUR | 19/308 | -7.00 EUR |

**Como leerlo:** se ordena por MEDIA por operacion, que es lo unico
comparable: cada regla cierra un numero distinto de operaciones, asi
que la que mas aguanta acumula menos total aunque sea mejor. La
columna `Ops` dice sobre cuantas se calcula cada fila. Mira tambien
`Peor`: una regla que gana mas pero con caidas grandes puede no
compensar.

## Conjunto

- Media neta: **-1.95%**
- Aciertos (>= 5 EUR limpios): 34/501 (7%)
- Resultado acumulado ficticio: -977.83 EUR sobre 501 x 100 EUR

## Analisis por factor

Cada factor se parte en tres grupos segun su valor y se compara como
acabaron. Si el grupo ALTO no va mejor que el BAJO, ese factor no
predice; si va peor, esta restando.

| Factor | Grupo | Ops | Media | Buenas | Malas |
|---|---|---|---|---|---|---|
| nota global | bajo | 167 | -1.35 EUR | 7% | 34% |
| nota global | medio | 167 | -2.12 EUR | 7% | 44% |
| nota global | alto | 167 | -2.38 EUR | 7% | 51% |
| puesto en el ranking | bajo | 167 | -2.20 EUR | 7% | 49% |
| puesto en el ranking | medio | 167 | -1.91 EUR | 7% | 43% |
| puesto en el ranking | alto | 167 | -1.75 EUR | 7% | 38% |
| potencial hasta objetivo | bajo | 167 | -2.33 EUR | 6% | 43% |
| potencial hasta objetivo | medio | 167 | -2.38 EUR | 4% | 47% |
| potencial hasta objetivo | alto | 167 | -1.14 EUR | 10% | 40% |
| dispersion | bajo | 167 | -2.15 EUR | 7% | 47% |
| dispersion | medio | 167 | -1.85 EUR | 8% | 43% |
| dispersion | alto | 167 | -1.85 EUR | 6% | 40% |
| % compra fuerte | bajo | 158 | -1.69 EUR | 6% | 39% |
| % compra fuerte | medio | 158 | -1.89 EUR | 8% | 44% |
| % compra fuerte | alto | 158 | -2.32 EUR | 5% | 44% |
| momentum 30d | bajo | 167 | -1.95 EUR | 7% | 44% |
| momentum 30d | medio | 167 | -2.08 EUR | 9% | 45% |
| momentum 30d | alto | 167 | -1.82 EUR | 5% | 41% |
| fuerza relativa | bajo | 167 | -2.43 EUR | 6% | 50% |
| fuerza relativa | medio | 167 | -1.84 EUR | 9% | 42% |
| fuerza relativa | alto | 167 | -1.59 EUR | 5% | 38% |
| RSI | bajo | 167 | -2.03 EUR | 7% | 46% |
| RSI | medio | 167 | -2.07 EUR | 9% | 47% |
| RSI | alto | 167 | -1.76 EUR | 4% | 37% |
| volumen relativo | bajo | 161 | -1.40 EUR | 12% | 42% |
| volumen relativo | medio | 161 | -2.22 EUR | 3% | 42% |
| volumen relativo | alto | 162 | -2.12 EUR | 6% | 42% |
| volatilidad | bajo | 161 | -1.29 EUR | 7% | 35% |
| volatilidad | medio | 161 | -2.32 EUR | 6% | 45% |
| volatilidad | alto | 162 | -2.12 EUR | 7% | 46% |
| liquidez | bajo | 161 | -2.22 EUR | 6% | 45% |
| liquidez | medio | 161 | -1.31 EUR | 9% | 39% |
| liquidez | alto | 162 | -2.20 EUR | 6% | 42% |
| distancia max 52s | bajo | 161 | -1.28 EUR | 9% | 40% |
| distancia max 52s | medio | 161 | -1.85 EUR | 6% | 42% |
| distancia max 52s | alto | 162 | -2.61 EUR | 5% | 44% |
| consenso | buy | 357 | -2.14 EUR | 6% | 43% |
| consenso | strong_buy | 144 | -1.49 EUR | 8% | 44% |
| tendencia tecnica | alcista | 252 | -2.23 EUR | 6% | 44% |
| tendencia tecnica | mixta | 143 | -2.01 EUR | 6% | 45% |
| tendencia tecnica | bajista | 106 | -1.21 EUR | 9% | 40% |
| tendencia analistas | mejorando | 224 | -1.90 EUR | 7% | 43% |
| tendencia analistas | estable | 172 | -2.54 EUR | 6% | 48% |
| tendencia analistas | empeorando | 20 | -1.59 EUR | 10% | 45% |
| regimen de mercado | neutro | 205 | -1.97 EUR | 8% | 44% |
| regimen de mercado | adverso | 181 | -1.04 EUR | 7% | 32% |
| regimen de mercado | favorable | 115 | -3.36 EUR | 3% | 59% |
| catalizador | con catalizador | 17 | -1.74 EUR | 6% | 35% |
| catalizador | sin catalizador | 484 | -1.96 EUR | 7% | 43% |

### Que factor separa mas

Diferencia entre el grupo alto y el bajo. Positivo = mas valor
es mejor. Negativo = el factor esta al reves y penaliza acertar.

| Factor | Bajo | Alto | Diferencia |
|---|---|---|---|
| potencial hasta objetivo | -2.33 | -1.14 | **+1.19 EUR** |
| fuerza relativa | -2.43 | -1.59 | **+0.84 EUR** |
| puesto en el ranking | -2.20 | -1.75 | **+0.45 EUR** |
| dispersion | -2.15 | -1.85 | **+0.30 EUR** |
| RSI | -2.03 | -1.76 | **+0.27 EUR** |
| momentum 30d | -1.95 | -1.82 | **+0.12 EUR** |
| liquidez | -2.22 | -2.20 | **+0.02 EUR** |
| % compra fuerte | -1.69 | -2.32 | **-0.63 EUR** |
| volumen relativo | -1.40 | -2.12 | **-0.72 EUR** |
| volatilidad | -1.29 | -2.12 | **-0.84 EUR** |
| nota global | -1.35 | -2.38 | **-1.02 EUR** |
| distancia max 52s | -1.28 | -2.61 | **-1.33 EUR** |

Los de arriba merecen MAS peso; los de abajo, menos o al reves.
