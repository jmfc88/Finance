# Simulacion en paralelo

Actualizado: 2027-01-01 08:10 · dia 131 de ejecucion
Proxima revision de ponderacion en 4 dias.

- Operaciones cerradas: **506**
- Operaciones abiertas: 73

## Como acabaron

| Estado | Ops | % del total | Media |
|---|---|---|---|
| top | 6 | 1% | +17.71 EUR |
| beneficio | 29 | 6% | +8.65 EUR |
| flojo | 225 | 44% | +1.35 EUR |
| plano | 28 | 6% | -1.61 EUR |
| perdida | 125 | 25% | -7.20 EUR |
| nefasta | 93 | 18% | -7.49 EUR |

## Por tramo del ranking

| Franja | Ops | Media neta | Con 5 EUR+ | Llegaron al suelo | Sesiones |
|---|---|---|---|---|---|---|
| 1-10 | 99 | -1.94% | 7/99 (7%) | 20/99 | 9 |
| 11-20 | 126 | -2.22% | 9/126 (7%) | 22/126 | 9 |
| 21-30 | 281 | -1.81% | 19/281 (7%) | 55/281 | 9 |

## Contra el indice

Lo unico que dice si la seleccion vale. Perder un 2% con el indice
cayendo un 4% es GANARLE al mercado; perderlo con el indice subiendo
un 3% es un desastre. El numero suelto no significa nada.

| Franja | Ops | Operacion | Indice | Diferencia | Ganan al indice |
|---|---|---|---|---|---|
| 1-10 | 54 | -1.44% | -0.15% | **-1.29%** | 18/54 (33%) |
| 11-20 | 76 | -1.28% | -0.59% | **-0.68%** | 36/76 (47%) |
| 21-30 | 189 | -0.44% | -0.63% | **+0.19%** | 97/189 (51%) |

**En conjunto:** -0.81% de media frente a -0.54% del indice, una diferencia de **-0.27%**. 151 de 319 operaciones (47%) batieron a su indice.

La seleccion NO esta aportando: habria salido mejor comprar el
indice. Aqui si toca revisar la ponderacion del scoring.


**Como leerlo:** si la fila `top` no supera claramente a `media` y
`cola`, el score NO esta ordenando bien y hay que revisar los pesos.

## Por motivo de salida

- **plazo maximo**: 90 operaciones, media +0.29%

## Comparacion de reglas de salida

Todas sobre las MISMAS operaciones y los mismos dias.

| Regla | Media | Ops | Total | Aciertos | Peor |
|---|---|---|---|---|---|
| trailing pegado (3%) | -0.48% | 203 | -97.29 EUR | 31/203 | -10.00 EUR |
| escalera + stop vol x4 | -0.57% | 288 | -164.68 EUR | 27/288 | -10.91 EUR |
| escalera + stop vol x2.5 | -1.55% | 326 | -506.45 EUR | 20/326 | -10.63 EUR |
| escalera + stop vol x3 | -1.59% | 321 | -511.53 EUR | 22/321 | -12.76 EUR |
| actual (8% / +5% / 5%) | -1.76% | 154 | -271.30 EUR | 22/154 | -10.00 EUR |
| arranca despues (+8%) | -1.83% | 142 | -259.38 EUR | 22/142 | -10.00 EUR |
| arranca antes (+3%) | -1.90% | 165 | -314.18 EUR | 22/165 | -10.00 EUR |
| LA REAL (escalera 25/08) | -1.94% | 506 | -981.49 EUR | 35/506 | -8.08 EUR |
| trailing suelto (7%) | -2.32% | 138 | -319.97 EUR | 20/138 | -10.00 EUR |
| sin trailing, solo stop | -2.59% | 130 | -337.34 EUR | 17/130 | -10.00 EUR |
| stop corto (5%) | -4.34% | 311 | -1350.40 EUR | 19/311 | -7.00 EUR |

**Como leerlo:** se ordena por MEDIA por operacion, que es lo unico
comparable: cada regla cierra un numero distinto de operaciones, asi
que la que mas aguanta acumula menos total aunque sea mejor. La
columna `Ops` dice sobre cuantas se calcula cada fila. Mira tambien
`Peor`: una regla que gana mas pero con caidas grandes puede no
compensar.

## Conjunto

- Media neta: **-1.94%**
- Aciertos (>= 5 EUR limpios): 35/506 (7%)
- Resultado acumulado ficticio: -981.49 EUR sobre 506 x 100 EUR

## Analisis por factor

Cada factor se parte en tres grupos segun su valor y se compara como
acabaron. Si el grupo ALTO no va mejor que el BAJO, ese factor no
predice; si va peor, esta restando.

| Factor | Grupo | Ops | Media | Buenas | Malas |
|---|---|---|---|---|---|---|
| nota global | bajo | 168 | -1.34 EUR | 7% | 33% |
| nota global | medio | 168 | -2.16 EUR | 7% | 45% |
| nota global | alto | 170 | -2.31 EUR | 7% | 51% |
| puesto en el ranking | bajo | 168 | -2.15 EUR | 7% | 49% |
| puesto en el ranking | medio | 168 | -1.98 EUR | 7% | 43% |
| puesto en el ranking | alto | 170 | -1.70 EUR | 6% | 37% |
| potencial hasta objetivo | bajo | 168 | -2.37 EUR | 6% | 43% |
| potencial hasta objetivo | medio | 168 | -2.39 EUR | 4% | 48% |
| potencial hasta objetivo | alto | 170 | -1.07 EUR | 11% | 39% |
| dispersion | bajo | 168 | -2.13 EUR | 7% | 47% |
| dispersion | medio | 168 | -1.83 EUR | 8% | 42% |
| dispersion | alto | 170 | -1.85 EUR | 6% | 40% |
| % compra fuerte | bajo | 159 | -1.64 EUR | 7% | 39% |
| % compra fuerte | medio | 159 | -1.94 EUR | 8% | 45% |
| % compra fuerte | alto | 160 | -2.30 EUR | 6% | 44% |
| momentum 30d | bajo | 168 | -1.93 EUR | 7% | 43% |
| momentum 30d | medio | 168 | -2.05 EUR | 10% | 45% |
| momentum 30d | alto | 170 | -1.84 EUR | 5% | 41% |
| fuerza relativa | bajo | 168 | -2.46 EUR | 6% | 50% |
| fuerza relativa | medio | 168 | -1.82 EUR | 9% | 42% |
| fuerza relativa | alto | 170 | -1.54 EUR | 6% | 38% |
| RSI | bajo | 168 | -2.01 EUR | 7% | 46% |
| RSI | medio | 168 | -2.03 EUR | 9% | 46% |
| RSI | alto | 170 | -1.78 EUR | 5% | 37% |
| volumen relativo | bajo | 163 | -1.43 EUR | 12% | 42% |
| volumen relativo | medio | 163 | -2.21 EUR | 3% | 42% |
| volumen relativo | alto | 163 | -2.07 EUR | 6% | 42% |
| volatilidad | bajo | 163 | -1.35 EUR | 7% | 36% |
| volatilidad | medio | 163 | -2.31 EUR | 6% | 45% |
| volatilidad | alto | 163 | -2.05 EUR | 7% | 45% |
| liquidez | bajo | 163 | -2.21 EUR | 6% | 45% |
| liquidez | medio | 163 | -1.31 EUR | 9% | 39% |
| liquidez | alto | 163 | -2.18 EUR | 6% | 42% |
| distancia max 52s | bajo | 163 | -1.27 EUR | 10% | 40% |
| distancia max 52s | medio | 163 | -1.82 EUR | 6% | 41% |
| distancia max 52s | alto | 163 | -2.62 EUR | 5% | 45% |
| consenso | buy | 360 | -2.15 EUR | 6% | 43% |
| consenso | strong_buy | 146 | -1.42 EUR | 9% | 44% |
| tendencia tecnica | alcista | 255 | -2.25 EUR | 6% | 44% |
| tendencia tecnica | mixta | 144 | -1.95 EUR | 7% | 44% |
| tendencia tecnica | bajista | 107 | -1.18 EUR | 9% | 39% |
| tendencia analistas | mejorando | 226 | -1.85 EUR | 8% | 43% |
| tendencia analistas | estable | 175 | -2.56 EUR | 6% | 49% |
| tendencia analistas | empeorando | 20 | -1.59 EUR | 10% | 45% |
| regimen de mercado | neutro | 207 | -1.96 EUR | 8% | 44% |
| regimen de mercado | adverso | 184 | -1.03 EUR | 8% | 32% |
| regimen de mercado | favorable | 115 | -3.36 EUR | 3% | 59% |
| catalizador | con catalizador | 17 | -1.74 EUR | 6% | 35% |
| catalizador | sin catalizador | 489 | -1.95 EUR | 7% | 43% |

### Que factor separa mas

Diferencia entre el grupo alto y el bajo. Positivo = mas valor
es mejor. Negativo = el factor esta al reves y penaliza acertar.

| Factor | Bajo | Alto | Diferencia |
|---|---|---|---|
| potencial hasta objetivo | -2.37 | -1.07 | **+1.30 EUR** |
| fuerza relativa | -2.46 | -1.54 | **+0.92 EUR** |
| puesto en el ranking | -2.15 | -1.70 | **+0.45 EUR** |
| dispersion | -2.13 | -1.85 | **+0.28 EUR** |
| RSI | -2.01 | -1.78 | **+0.23 EUR** |
| momentum 30d | -1.93 | -1.84 | **+0.09 EUR** |
| liquidez | -2.21 | -2.18 | **+0.03 EUR** |
| volumen relativo | -1.43 | -2.07 | **-0.64 EUR** |
| % compra fuerte | -1.64 | -2.30 | **-0.66 EUR** |
| volatilidad | -1.35 | -2.05 | **-0.70 EUR** |
| nota global | -1.34 | -2.31 | **-0.97 EUR** |
| distancia max 52s | -1.27 | -2.62 | **-1.35 EUR** |

Los de arriba merecen MAS peso; los de abajo, menos o al reves.
