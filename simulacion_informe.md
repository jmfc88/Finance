# Simulacion en paralelo

Actualizado: 2026-12-01 08:33 · dia 100 de ejecucion
Proxima revision de ponderacion en 5 dias.

- Operaciones cerradas: **407**
- Operaciones abiertas: 62

## Como acabaron

| Estado | Ops | % del total | Media |
|---|---|---|---|
| top | 4 | 1% | +16.71 EUR |
| beneficio | 18 | 4% | +8.53 EUR |
| flojo | 173 | 43% | +1.33 EUR |
| plano | 20 | 5% | -1.81 EUR |
| perdida | 105 | 26% | -7.31 EUR |
| nefasta | 87 | 21% | -7.45 EUR |

## Por tramo del ranking

| Franja | Ops | Media neta | Con 5 EUR+ | Llegaron al suelo | Sesiones |
|---|---|---|---|---|---|---|
| 1-10 | 81 | -2.15% | 5/81 (6%) | 16/81 | 9 |
| 11-20 | 104 | -2.49% | 8/104 (8%) | 17/104 | 9 |
| 21-30 | 222 | -2.56% | 9/222 (4%) | 37/222 | 9 |

## Contra el indice

Lo unico que dice si la seleccion vale. Perder un 2% con el indice
cayendo un 4% es GANARLE al mercado; perderlo con el indice subiendo
un 3% es un desastre. El numero suelto no significa nada.

| Franja | Ops | Operacion | Indice | Diferencia | Ganan al indice |
|---|---|---|---|---|---|
| 1-10 | 36 | -1.64% | -0.82% | **-0.82%** | 13/36 (36%) |
| 11-20 | 54 | -1.42% | -0.71% | **-0.70%** | 27/54 (50%) |
| 21-30 | 131 | -1.15% | -0.32% | **-0.84%** | 61/131 (47%) |

**En conjunto:** -1.30% de media frente a -0.50% del indice, una diferencia de **-0.80%**. 101 de 221 operaciones (46%) batieron a su indice.

La seleccion NO esta aportando: habria salido mejor comprar el
indice. Aqui si toca revisar la ponderacion del scoring.


**Como leerlo:** si la fila `top` no supera claramente a `media` y
`cola`, el score NO esta ordenando bien y hay que revisar los pesos.

## Por motivo de salida

- **plazo maximo**: 59 operaciones, media -0.49%

## Comparacion de reglas de salida

Todas sobre las MISMAS operaciones y los mismos dias.

| Regla | Media | Ops | Total | Aciertos | Peor |
|---|---|---|---|---|---|
| escalera + stop vol x4 | -0.84% | 198 | -166.00 EUR | 16/198 | -10.91 EUR |
| trailing pegado (3%) | -1.44% | 154 | -221.53 EUR | 20/154 | -10.00 EUR |
| escalera + stop vol x2.5 | -1.56% | 228 | -355.09 EUR | 14/228 | -10.63 EUR |
| escalera + stop vol x3 | -1.69% | 223 | -377.51 EUR | 14/223 | -12.76 EUR |
| LA REAL (escalera 25/08) | -2.46% | 407 | -1002.27 EUR | 22/407 | -8.08 EUR |
| arranca antes (+3%) | -2.91% | 127 | -369.73 EUR | 15/127 | -10.00 EUR |
| actual (8% / +5% / 5%) | -2.96% | 117 | -346.51 EUR | 15/117 | -10.00 EUR |
| arranca despues (+8%) | -3.14% | 107 | -336.43 EUR | 15/107 | -10.00 EUR |
| trailing suelto (7%) | -3.59% | 106 | -380.63 EUR | 14/106 | -10.00 EUR |
| sin trailing, solo stop | -3.97% | 99 | -392.83 EUR | 12/99 | -10.00 EUR |
| stop corto (5%) | -4.86% | 250 | -1215.39 EUR | 14/250 | -7.00 EUR |

**Como leerlo:** se ordena por MEDIA por operacion, que es lo unico
comparable: cada regla cierra un numero distinto de operaciones, asi
que la que mas aguanta acumula menos total aunque sea mejor. La
columna `Ops` dice sobre cuantas se calcula cada fila. Mira tambien
`Peor`: una regla que gana mas pero con caidas grandes puede no
compensar.

## Conjunto

- Media neta: **-2.46%**
- Aciertos (>= 5 EUR limpios): 22/407 (5%)
- Resultado acumulado ficticio: -1002.27 EUR sobre 407 x 100 EUR

## Analisis por factor

Cada factor se parte en tres grupos segun su valor y se compara como
acabaron. Si el grupo ALTO no va mejor que el BAJO, ese factor no
predice; si va peor, esta restando.

| Factor | Grupo | Ops | Media | Buenas | Malas |
|---|---|---|---|---|---|---|
| nota global | bajo | 135 | -1.65 EUR | 4% | 35% |
| nota global | medio | 135 | -3.39 EUR | 4% | 55% |
| nota global | alto | 137 | -2.35 EUR | 7% | 52% |
| puesto en el ranking | bajo | 135 | -2.31 EUR | 6% | 50% |
| puesto en el ranking | medio | 135 | -2.83 EUR | 6% | 50% |
| puesto en el ranking | alto | 137 | -2.25 EUR | 4% | 42% |
| potencial hasta objetivo | bajo | 135 | -2.68 EUR | 5% | 47% |
| potencial hasta objetivo | medio | 135 | -2.71 EUR | 4% | 49% |
| potencial hasta objetivo | alto | 137 | -2.01 EUR | 7% | 46% |
| dispersion | bajo | 135 | -2.44 EUR | 6% | 50% |
| dispersion | medio | 135 | -2.77 EUR | 4% | 47% |
| dispersion | alto | 137 | -2.19 EUR | 6% | 44% |
| % compra fuerte | bajo | 128 | -2.66 EUR | 4% | 46% |
| % compra fuerte | medio | 128 | -2.03 EUR | 7% | 46% |
| % compra fuerte | alto | 128 | -2.67 EUR | 5% | 47% |
| momentum 30d | bajo | 135 | -2.19 EUR | 7% | 46% |
| momentum 30d | medio | 135 | -2.42 EUR | 7% | 47% |
| momentum 30d | alto | 137 | -2.78 EUR | 3% | 48% |
| fuerza relativa | bajo | 135 | -2.64 EUR | 6% | 52% |
| fuerza relativa | medio | 135 | -2.41 EUR | 7% | 47% |
| fuerza relativa | alto | 137 | -2.34 EUR | 4% | 43% |
| RSI | bajo | 135 | -2.21 EUR | 7% | 47% |
| RSI | medio | 135 | -2.64 EUR | 7% | 50% |
| RSI | alto | 137 | -2.54 EUR | 3% | 45% |
| volumen relativo | bajo | 130 | -2.15 EUR | 9% | 48% |
| volumen relativo | medio | 130 | -2.33 EUR | 3% | 43% |
| volumen relativo | alto | 130 | -2.84 EUR | 4% | 47% |
| volatilidad | bajo | 130 | -1.84 EUR | 7% | 39% |
| volatilidad | medio | 130 | -2.34 EUR | 6% | 45% |
| volatilidad | alto | 130 | -3.13 EUR | 3% | 53% |
| liquidez | bajo | 130 | -2.60 EUR | 5% | 48% |
| liquidez | medio | 130 | -2.25 EUR | 5% | 45% |
| liquidez | alto | 130 | -2.46 EUR | 5% | 45% |
| distancia max 52s | bajo | 130 | -1.93 EUR | 6% | 42% |
| distancia max 52s | medio | 130 | -2.35 EUR | 5% | 46% |
| distancia max 52s | alto | 130 | -3.03 EUR | 5% | 49% |
| consenso | buy | 290 | -2.48 EUR | 5% | 46% |
| consenso | strong_buy | 117 | -2.42 EUR | 6% | 50% |
| tendencia tecnica | alcista | 201 | -2.77 EUR | 5% | 49% |
| tendencia tecnica | mixta | 115 | -2.72 EUR | 4% | 50% |
| tendencia tecnica | bajista | 91 | -1.45 EUR | 8% | 40% |
| tendencia analistas | mejorando | 185 | -2.42 EUR | 5% | 46% |
| tendencia analistas | estable | 139 | -2.84 EUR | 6% | 52% |
| tendencia analistas | empeorando | 16 | -2.66 EUR | 6% | 56% |
| regimen de mercado | neutro | 182 | -2.05 EUR | 8% | 45% |
| regimen de mercado | favorable | 115 | -3.36 EUR | 3% | 59% |
| regimen de mercado | adverso | 110 | -2.20 EUR | 4% | 39% |
| catalizador | con catalizador | 16 | -1.90 EUR | 6% | 38% |
| catalizador | sin catalizador | 391 | -2.49 EUR | 5% | 48% |

### Que factor separa mas

Diferencia entre el grupo alto y el bajo. Positivo = mas valor
es mejor. Negativo = el factor esta al reves y penaliza acertar.

| Factor | Bajo | Alto | Diferencia |
|---|---|---|---|
| potencial hasta objetivo | -2.68 | -2.01 | **+0.67 EUR** |
| fuerza relativa | -2.64 | -2.34 | **+0.30 EUR** |
| dispersion | -2.44 | -2.19 | **+0.25 EUR** |
| liquidez | -2.60 | -2.46 | **+0.13 EUR** |
| puesto en el ranking | -2.31 | -2.25 | **+0.06 EUR** |
| % compra fuerte | -2.66 | -2.67 | **-0.02 EUR** |
| RSI | -2.21 | -2.54 | **-0.33 EUR** |
| momentum 30d | -2.19 | -2.78 | **-0.59 EUR** |
| volumen relativo | -2.15 | -2.84 | **-0.69 EUR** |
| nota global | -1.65 | -2.35 | **-0.69 EUR** |
| distancia max 52s | -1.93 | -3.03 | **-1.10 EUR** |
| volatilidad | -1.84 | -3.13 | **-1.29 EUR** |

Los de arriba merecen MAS peso; los de abajo, menos o al reves.
