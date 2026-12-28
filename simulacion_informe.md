# Simulacion en paralelo

Actualizado: 2026-12-28 16:25 · dia 127 de ejecucion
Proxima revision de ponderacion en 8 dias.

- Operaciones cerradas: **500**
- Operaciones abiertas: 65

## Como acabaron

| Estado | Ops | % del total | Media |
|---|---|---|---|
| top | 6 | 1% | +17.71 EUR |
| beneficio | 28 | 6% | +8.73 EUR |
| flojo | 222 | 44% | +1.36 EUR |
| plano | 28 | 6% | -1.61 EUR |
| perdida | 124 | 25% | -7.23 EUR |
| nefasta | 92 | 18% | -7.49 EUR |

## Por tramo del ranking

| Franja | Ops | Media neta | Con 5 EUR+ | Llegaron al suelo | Sesiones |
|---|---|---|---|---|---|---|
| 1-10 | 98 | -2.03% | 6/98 (6%) | 19/98 | 9 |
| 11-20 | 125 | -2.17% | 9/125 (7%) | 22/125 | 9 |
| 21-30 | 277 | -1.83% | 19/277 (7%) | 55/277 | 9 |

## Contra el indice

Lo unico que dice si la seleccion vale. Perder un 2% con el indice
cayendo un 4% es GANARLE al mercado; perderlo con el indice subiendo
un 3% es un desastre. El numero suelto no significa nada.

| Franja | Ops | Operacion | Indice | Diferencia | Ganan al indice |
|---|---|---|---|---|---|
| 1-10 | 53 | -1.59% | -0.29% | **-1.30%** | 18/53 (34%) |
| 11-20 | 75 | -1.18% | -0.58% | **-0.60%** | 36/75 (48%) |
| 21-30 | 185 | -0.44% | -0.71% | **+0.27%** | 97/185 (52%) |

**En conjunto:** -0.81% de media frente a -0.61% del indice, una diferencia de **-0.21%**. 151 de 313 operaciones (48%) batieron a su indice.

La seleccion NO esta aportando: habria salido mejor comprar el
indice. Aqui si toca revisar la ponderacion del scoring.


**Como leerlo:** si la fila `top` no supera claramente a `media` y
`cola`, el score NO esta ordenando bien y hay que revisar los pesos.

## Por motivo de salida

- **plazo maximo**: 88 operaciones, media +0.35%

## Comparacion de reglas de salida

Todas sobre las MISMAS operaciones y los mismos dias.

| Regla | Media | Ops | Total | Aciertos | Peor |
|---|---|---|---|---|---|
| trailing pegado (3%) | -0.50% | 200 | -99.77 EUR | 30/200 | -10.00 EUR |
| escalera + stop vol x4 | -0.57% | 283 | -160.84 EUR | 26/283 | -10.91 EUR |
| escalera + stop vol x2.5 | -1.55% | 320 | -495.63 EUR | 19/320 | -10.63 EUR |
| escalera + stop vol x3 | -1.58% | 315 | -498.65 EUR | 21/315 | -12.76 EUR |
| actual (8% / +5% / 5%) | -1.76% | 152 | -267.35 EUR | 22/152 | -10.00 EUR |
| arranca despues (+8%) | -1.82% | 140 | -255.43 EUR | 22/140 | -10.00 EUR |
| arranca antes (+3%) | -1.88% | 163 | -306.11 EUR | 22/163 | -10.00 EUR |
| LA REAL (escalera 25/08) | -1.96% | 500 | -978.02 EUR | 34/500 | -8.08 EUR |
| trailing suelto (7%) | -2.32% | 136 | -316.02 EUR | 20/136 | -10.00 EUR |
| sin trailing, solo stop | -2.60% | 128 | -333.39 EUR | 17/128 | -10.00 EUR |
| stop corto (5%) | -4.34% | 307 | -1332.45 EUR | 19/307 | -7.00 EUR |

**Como leerlo:** se ordena por MEDIA por operacion, que es lo unico
comparable: cada regla cierra un numero distinto de operaciones, asi
que la que mas aguanta acumula menos total aunque sea mejor. La
columna `Ops` dice sobre cuantas se calcula cada fila. Mira tambien
`Peor`: una regla que gana mas pero con caidas grandes puede no
compensar.

## Conjunto

- Media neta: **-1.96%**
- Aciertos (>= 5 EUR limpios): 34/500 (7%)
- Resultado acumulado ficticio: -978.02 EUR sobre 500 x 100 EUR

## Analisis por factor

Cada factor se parte en tres grupos segun su valor y se compara como
acabaron. Si el grupo ALTO no va mejor que el BAJO, ese factor no
predice; si va peor, esta restando.

| Factor | Grupo | Ops | Media | Buenas | Malas |
|---|---|---|---|---|---|---|
| nota global | bajo | 166 | -1.36 EUR | 7% | 34% |
| nota global | medio | 166 | -2.14 EUR | 7% | 45% |
| nota global | alto | 168 | -2.36 EUR | 7% | 51% |
| puesto en el ranking | bajo | 166 | -2.17 EUR | 7% | 49% |
| puesto en el ranking | medio | 166 | -1.98 EUR | 7% | 43% |
| puesto en el ranking | alto | 168 | -1.73 EUR | 7% | 38% |
| potencial hasta objetivo | bajo | 166 | -2.35 EUR | 6% | 43% |
| potencial hasta objetivo | medio | 166 | -2.34 EUR | 4% | 47% |
| potencial hasta objetivo | alto | 168 | -1.18 EUR | 10% | 40% |
| dispersion | bajo | 166 | -2.16 EUR | 7% | 48% |
| dispersion | medio | 166 | -1.87 EUR | 8% | 43% |
| dispersion | alto | 168 | -1.84 EUR | 6% | 39% |
| % compra fuerte | bajo | 157 | -1.70 EUR | 6% | 39% |
| % compra fuerte | medio | 157 | -1.91 EUR | 8% | 45% |
| % compra fuerte | alto | 159 | -2.30 EUR | 5% | 44% |
| momentum 30d | bajo | 166 | -1.97 EUR | 7% | 44% |
| momentum 30d | medio | 166 | -2.04 EUR | 9% | 45% |
| momentum 30d | alto | 168 | -1.86 EUR | 5% | 41% |
| fuerza relativa | bajo | 166 | -2.45 EUR | 6% | 50% |
| fuerza relativa | medio | 166 | -1.85 EUR | 9% | 42% |
| fuerza relativa | alto | 168 | -1.57 EUR | 5% | 38% |
| RSI | bajo | 166 | -2.04 EUR | 7% | 46% |
| RSI | medio | 166 | -2.03 EUR | 9% | 46% |
| RSI | alto | 168 | -1.80 EUR | 4% | 37% |
| volumen relativo | bajo | 161 | -1.40 EUR | 12% | 42% |
| volumen relativo | medio | 161 | -2.21 EUR | 3% | 42% |
| volumen relativo | alto | 161 | -2.14 EUR | 6% | 42% |
| volatilidad | bajo | 161 | -1.34 EUR | 7% | 35% |
| volatilidad | medio | 161 | -2.29 EUR | 6% | 45% |
| volatilidad | alto | 161 | -2.12 EUR | 7% | 46% |
| liquidez | bajo | 161 | -2.24 EUR | 6% | 45% |
| liquidez | medio | 161 | -1.34 EUR | 9% | 39% |
| liquidez | alto | 161 | -2.16 EUR | 6% | 42% |
| distancia max 52s | bajo | 161 | -1.28 EUR | 9% | 40% |
| distancia max 52s | medio | 161 | -1.85 EUR | 6% | 42% |
| distancia max 52s | alto | 161 | -2.63 EUR | 5% | 45% |
| consenso | buy | 356 | -2.15 EUR | 6% | 43% |
| consenso | strong_buy | 144 | -1.49 EUR | 8% | 44% |
| tendencia tecnica | alcista | 252 | -2.23 EUR | 6% | 44% |
| tendencia tecnica | mixta | 142 | -2.02 EUR | 6% | 45% |
| tendencia tecnica | bajista | 106 | -1.21 EUR | 9% | 40% |
| tendencia analistas | mejorando | 223 | -1.91 EUR | 7% | 43% |
| tendencia analistas | estable | 172 | -2.54 EUR | 6% | 48% |
| tendencia analistas | empeorando | 20 | -1.59 EUR | 10% | 45% |
| regimen de mercado | neutro | 205 | -1.97 EUR | 8% | 44% |
| regimen de mercado | adverso | 180 | -1.05 EUR | 7% | 32% |
| regimen de mercado | favorable | 115 | -3.36 EUR | 3% | 59% |
| catalizador | con catalizador | 17 | -1.74 EUR | 6% | 35% |
| catalizador | sin catalizador | 483 | -1.96 EUR | 7% | 43% |

### Que factor separa mas

Diferencia entre el grupo alto y el bajo. Positivo = mas valor
es mejor. Negativo = el factor esta al reves y penaliza acertar.

| Factor | Bajo | Alto | Diferencia |
|---|---|---|---|
| potencial hasta objetivo | -2.35 | -1.18 | **+1.17 EUR** |
| fuerza relativa | -2.45 | -1.57 | **+0.87 EUR** |
| puesto en el ranking | -2.17 | -1.73 | **+0.44 EUR** |
| dispersion | -2.16 | -1.84 | **+0.33 EUR** |
| RSI | -2.04 | -1.80 | **+0.24 EUR** |
| momentum 30d | -1.97 | -1.86 | **+0.10 EUR** |
| liquidez | -2.24 | -2.16 | **+0.08 EUR** |
| % compra fuerte | -1.70 | -2.30 | **-0.60 EUR** |
| volumen relativo | -1.40 | -2.14 | **-0.74 EUR** |
| volatilidad | -1.34 | -2.12 | **-0.78 EUR** |
| nota global | -1.36 | -2.36 | **-0.99 EUR** |
| distancia max 52s | -1.28 | -2.63 | **-1.35 EUR** |

Los de arriba merecen MAS peso; los de abajo, menos o al reves.
