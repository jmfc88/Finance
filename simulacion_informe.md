# Simulacion en paralelo

Actualizado: 2026-12-10 22:29 · dia 109 de ejecucion
Proxima revision de ponderacion en 11 dias.

- Operaciones cerradas: **447**
- Operaciones abiertas: 64

## Como acabaron

| Estado | Ops | % del total | Media |
|---|---|---|---|
| top | 4 | 1% | +16.71 EUR |
| beneficio | 20 | 4% | +8.59 EUR |
| flojo | 201 | 45% | +1.36 EUR |
| plano | 24 | 5% | -1.72 EUR |
| perdida | 107 | 24% | -7.29 EUR |
| nefasta | 91 | 20% | -7.48 EUR |

## Por tramo del ranking

| Franja | Ops | Media neta | Con 5 EUR+ | Llegaron al suelo | Sesiones |
|---|---|---|---|---|---|---|
| 1-10 | 86 | -2.07% | 5/86 (6%) | 16/86 | 9 |
| 11-20 | 116 | -2.14% | 9/116 (8%) | 21/116 | 9 |
| 21-30 | 245 | -2.30% | 10/245 (4%) | 42/245 | 9 |

## Contra el indice

Lo unico que dice si la seleccion vale. Perder un 2% con el indice
cayendo un 4% es GANARLE al mercado; perderlo con el indice subiendo
un 3% es un desastre. El numero suelto no significa nada.

| Franja | Ops | Operacion | Indice | Diferencia | Ganan al indice |
|---|---|---|---|---|---|
| 1-10 | 41 | -1.54% | -0.38% | **-1.16%** | 14/41 (34%) |
| 11-20 | 66 | -1.00% | -0.55% | **-0.45%** | 34/66 (52%) |
| 21-30 | 153 | -0.89% | -0.34% | **-0.56%** | 75/153 (49%) |

**En conjunto:** -1.02% de media frente a -0.40% del indice, una diferencia de **-0.63%**. 123 de 260 operaciones (47%) batieron a su indice.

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
| escalera + stop vol x2.5 | -1.66% | 267 | -442.85 EUR | 14/267 | -10.63 EUR |
| escalera + stop vol x3 | -1.77% | 262 | -463.48 EUR | 14/262 | -12.76 EUR |
| LA REAL (escalera 25/08) | -2.21% | 447 | -989.69 EUR | 24/447 | -8.08 EUR |
| actual (8% / +5% / 5%) | -2.48% | 132 | -326.74 EUR | 16/132 | -10.00 EUR |
| arranca antes (+3%) | -2.55% | 142 | -361.69 EUR | 16/142 | -10.00 EUR |
| arranca despues (+8%) | -2.60% | 122 | -316.66 EUR | 16/122 | -10.00 EUR |
| trailing suelto (7%) | -3.02% | 120 | -361.82 EUR | 15/120 | -10.00 EUR |
| sin trailing, solo stop | -3.31% | 113 | -374.02 EUR | 13/113 | -10.00 EUR |
| stop corto (5%) | -4.66% | 273 | -1272.65 EUR | 14/273 | -7.00 EUR |

**Como leerlo:** se ordena por MEDIA por operacion, que es lo unico
comparable: cada regla cierra un numero distinto de operaciones, asi
que la que mas aguanta acumula menos total aunque sea mejor. La
columna `Ops` dice sobre cuantas se calcula cada fila. Mira tambien
`Peor`: una regla que gana mas pero con caidas grandes puede no
compensar.

## Conjunto

- Media neta: **-2.21%**
- Aciertos (>= 5 EUR limpios): 24/447 (5%)
- Resultado acumulado ficticio: -989.69 EUR sobre 447 x 100 EUR

## Analisis por factor

Cada factor se parte en tres grupos segun su valor y se compara como
acabaron. Si el grupo ALTO no va mejor que el BAJO, ese factor no
predice; si va peor, esta restando.

| Factor | Grupo | Ops | Media | Buenas | Malas |
|---|---|---|---|---|---|---|
| nota global | bajo | 149 | -1.61 EUR | 4% | 34% |
| nota global | medio | 149 | -2.60 EUR | 5% | 47% |
| nota global | alto | 149 | -2.44 EUR | 7% | 52% |
| puesto en el ranking | bajo | 149 | -2.09 EUR | 7% | 48% |
| puesto en el ranking | medio | 149 | -2.48 EUR | 5% | 46% |
| puesto en el ranking | alto | 149 | -2.07 EUR | 4% | 39% |
| potencial hasta objetivo | bajo | 149 | -2.60 EUR | 5% | 45% |
| potencial hasta objetivo | medio | 149 | -2.50 EUR | 3% | 46% |
| potencial hasta objetivo | alto | 149 | -1.54 EUR | 8% | 42% |
| dispersion | bajo | 149 | -2.11 EUR | 6% | 46% |
| dispersion | medio | 149 | -2.63 EUR | 5% | 46% |
| dispersion | alto | 149 | -1.90 EUR | 5% | 40% |
| % compra fuerte | bajo | 140 | -2.42 EUR | 4% | 44% |
| % compra fuerte | medio | 140 | -1.89 EUR | 7% | 44% |
| % compra fuerte | alto | 141 | -2.35 EUR | 5% | 44% |
| momentum 30d | bajo | 149 | -2.04 EUR | 6% | 44% |
| momentum 30d | medio | 149 | -2.37 EUR | 7% | 47% |
| momentum 30d | alto | 149 | -2.24 EUR | 3% | 42% |
| fuerza relativa | bajo | 149 | -2.57 EUR | 6% | 51% |
| fuerza relativa | medio | 149 | -1.94 EUR | 7% | 42% |
| fuerza relativa | alto | 149 | -2.13 EUR | 3% | 40% |
| RSI | bajo | 149 | -2.24 EUR | 6% | 47% |
| RSI | medio | 149 | -2.32 EUR | 7% | 47% |
| RSI | alto | 149 | -2.08 EUR | 3% | 39% |
| volumen relativo | bajo | 143 | -1.84 EUR | 9% | 44% |
| volumen relativo | medio | 143 | -2.15 EUR | 3% | 41% |
| volumen relativo | alto | 144 | -2.55 EUR | 4% | 44% |
| volatilidad | bajo | 143 | -1.56 EUR | 6% | 36% |
| volatilidad | medio | 143 | -2.21 EUR | 6% | 44% |
| volatilidad | alto | 144 | -2.77 EUR | 3% | 49% |
| liquidez | bajo | 143 | -2.36 EUR | 6% | 46% |
| liquidez | medio | 143 | -2.12 EUR | 4% | 42% |
| liquidez | alto | 144 | -2.06 EUR | 6% | 41% |
| distancia max 52s | bajo | 143 | -1.65 EUR | 7% | 40% |
| distancia max 52s | medio | 143 | -2.06 EUR | 5% | 43% |
| distancia max 52s | alto | 144 | -2.82 EUR | 4% | 47% |
| consenso | buy | 321 | -2.21 EUR | 5% | 43% |
| consenso | strong_buy | 126 | -2.21 EUR | 6% | 48% |
| tendencia tecnica | alcista | 225 | -2.55 EUR | 4% | 46% |
| tendencia tecnica | mixta | 126 | -2.36 EUR | 5% | 47% |
| tendencia tecnica | bajista | 96 | -1.23 EUR | 8% | 38% |
| tendencia analistas | mejorando | 200 | -2.17 EUR | 6% | 44% |
| tendencia analistas | estable | 152 | -2.61 EUR | 6% | 49% |
| tendencia analistas | empeorando | 18 | -2.35 EUR | 6% | 50% |
| regimen de mercado | neutro | 187 | -1.99 EUR | 8% | 44% |
| regimen de mercado | adverso | 145 | -1.59 EUR | 3% | 33% |
| regimen de mercado | favorable | 115 | -3.36 EUR | 3% | 59% |
| catalizador | con catalizador | 17 | -1.74 EUR | 6% | 35% |
| catalizador | sin catalizador | 430 | -2.23 EUR | 5% | 45% |

### Que factor separa mas

Diferencia entre el grupo alto y el bajo. Positivo = mas valor
es mejor. Negativo = el factor esta al reves y penaliza acertar.

| Factor | Bajo | Alto | Diferencia |
|---|---|---|---|
| potencial hasta objetivo | -2.60 | -1.54 | **+1.07 EUR** |
| fuerza relativa | -2.57 | -2.13 | **+0.44 EUR** |
| liquidez | -2.36 | -2.06 | **+0.30 EUR** |
| dispersion | -2.11 | -1.90 | **+0.21 EUR** |
| RSI | -2.24 | -2.08 | **+0.15 EUR** |
| % compra fuerte | -2.42 | -2.35 | **+0.08 EUR** |
| puesto en el ranking | -2.09 | -2.07 | **+0.03 EUR** |
| momentum 30d | -2.04 | -2.24 | **-0.20 EUR** |
| volumen relativo | -1.84 | -2.55 | **-0.72 EUR** |
| nota global | -1.61 | -2.44 | **-0.84 EUR** |
| distancia max 52s | -1.65 | -2.82 | **-1.16 EUR** |
| volatilidad | -1.56 | -2.77 | **-1.20 EUR** |

Los de arriba merecen MAS peso; los de abajo, menos o al reves.
