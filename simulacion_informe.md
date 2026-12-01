# Simulacion en paralelo

Actualizado: 2026-12-01 03:50 · dia 100 de ejecucion
Proxima revision de ponderacion en 5 dias.

- Operaciones cerradas: **406**
- Operaciones abiertas: 63

## Como acabaron

| Estado | Ops | % del total | Media |
|---|---|---|---|
| top | 4 | 1% | +16.71 EUR |
| beneficio | 18 | 4% | +8.53 EUR |
| flojo | 172 | 42% | +1.33 EUR |
| plano | 20 | 5% | -1.81 EUR |
| perdida | 105 | 26% | -7.31 EUR |
| nefasta | 87 | 21% | -7.45 EUR |

## Por tramo del ranking

| Franja | Ops | Media neta | Con 5 EUR+ | Llegaron al suelo | Sesiones |
|---|---|---|---|---|---|---|
| 1-10 | 81 | -2.15% | 5/81 (6%) | 16/81 | 9 |
| 11-20 | 104 | -2.49% | 8/104 (8%) | 17/104 | 9 |
| 21-30 | 221 | -2.58% | 9/221 (4%) | 37/221 | 9 |

## Contra el indice

Lo unico que dice si la seleccion vale. Perder un 2% con el indice
cayendo un 4% es GANARLE al mercado; perderlo con el indice subiendo
un 3% es un desastre. El numero suelto no significa nada.

| Franja | Ops | Operacion | Indice | Diferencia | Ganan al indice |
|---|---|---|---|---|---|
| 1-10 | 36 | -1.64% | -0.82% | **-0.82%** | 13/36 (36%) |
| 11-20 | 54 | -1.42% | -0.71% | **-0.70%** | 27/54 (50%) |
| 21-30 | 130 | -1.17% | -0.35% | **-0.82%** | 61/130 (47%) |

**En conjunto:** -1.31% de media frente a -0.52% del indice, una diferencia de **-0.79%**. 101 de 220 operaciones (46%) batieron a su indice.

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
| escalera + stop vol x4 | -0.85% | 197 | -167.00 EUR | 16/197 | -10.91 EUR |
| trailing pegado (3%) | -1.44% | 154 | -221.53 EUR | 20/154 | -10.00 EUR |
| escalera + stop vol x2.5 | -1.57% | 227 | -356.09 EUR | 14/227 | -10.63 EUR |
| escalera + stop vol x3 | -1.71% | 222 | -378.51 EUR | 14/222 | -12.76 EUR |
| LA REAL (escalera 25/08) | -2.47% | 406 | -1003.27 EUR | 22/406 | -8.08 EUR |
| arranca antes (+3%) | -2.91% | 126 | -366.89 EUR | 15/126 | -10.00 EUR |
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

- Media neta: **-2.47%**
- Aciertos (>= 5 EUR limpios): 22/406 (5%)
- Resultado acumulado ficticio: -1003.27 EUR sobre 406 x 100 EUR

## Analisis por factor

Cada factor se parte en tres grupos segun su valor y se compara como
acabaron. Si el grupo ALTO no va mejor que el BAJO, ese factor no
predice; si va peor, esta restando.

| Factor | Grupo | Ops | Media | Buenas | Malas |
|---|---|---|---|---|---|---|
| nota global | bajo | 135 | -1.72 EUR | 4% | 36% |
| nota global | medio | 135 | -3.32 EUR | 4% | 54% |
| nota global | alto | 136 | -2.37 EUR | 7% | 52% |
| puesto en el ranking | bajo | 135 | -2.31 EUR | 6% | 50% |
| puesto en el ranking | medio | 135 | -2.83 EUR | 6% | 50% |
| puesto en el ranking | alto | 136 | -2.27 EUR | 4% | 42% |
| potencial hasta objetivo | bajo | 135 | -2.68 EUR | 5% | 47% |
| potencial hasta objetivo | medio | 135 | -2.71 EUR | 4% | 49% |
| potencial hasta objetivo | alto | 136 | -2.03 EUR | 7% | 46% |
| dispersion | bajo | 135 | -2.44 EUR | 6% | 50% |
| dispersion | medio | 135 | -2.77 EUR | 4% | 47% |
| dispersion | alto | 136 | -2.21 EUR | 6% | 44% |
| % compra fuerte | bajo | 127 | -2.69 EUR | 4% | 46% |
| % compra fuerte | medio | 127 | -1.98 EUR | 7% | 46% |
| % compra fuerte | alto | 129 | -2.72 EUR | 5% | 47% |
| momentum 30d | bajo | 135 | -2.19 EUR | 7% | 46% |
| momentum 30d | medio | 135 | -2.48 EUR | 7% | 48% |
| momentum 30d | alto | 136 | -2.74 EUR | 3% | 48% |
| fuerza relativa | bajo | 135 | -2.64 EUR | 6% | 52% |
| fuerza relativa | medio | 135 | -2.41 EUR | 7% | 47% |
| fuerza relativa | alto | 136 | -2.36 EUR | 4% | 43% |
| RSI | bajo | 135 | -2.19 EUR | 7% | 47% |
| RSI | medio | 135 | -2.73 EUR | 7% | 51% |
| RSI | alto | 136 | -2.50 EUR | 3% | 44% |
| volumen relativo | bajo | 129 | -2.17 EUR | 9% | 48% |
| volumen relativo | medio | 129 | -2.35 EUR | 3% | 43% |
| volumen relativo | alto | 131 | -2.81 EUR | 4% | 47% |
| volatilidad | bajo | 129 | -1.86 EUR | 7% | 40% |
| volatilidad | medio | 129 | -2.29 EUR | 6% | 45% |
| volatilidad | alto | 131 | -3.17 EUR | 3% | 53% |
| liquidez | bajo | 129 | -2.62 EUR | 5% | 49% |
| liquidez | medio | 129 | -2.27 EUR | 5% | 44% |
| liquidez | alto | 131 | -2.44 EUR | 5% | 45% |
| distancia max 52s | bajo | 129 | -1.93 EUR | 6% | 43% |
| distancia max 52s | medio | 129 | -2.35 EUR | 5% | 46% |
| distancia max 52s | alto | 131 | -3.05 EUR | 5% | 50% |
| consenso | buy | 289 | -2.49 EUR | 5% | 46% |
| consenso | strong_buy | 117 | -2.42 EUR | 6% | 50% |
| tendencia tecnica | alcista | 200 | -2.79 EUR | 5% | 49% |
| tendencia tecnica | mixta | 115 | -2.72 EUR | 4% | 50% |
| tendencia tecnica | bajista | 91 | -1.45 EUR | 8% | 40% |
| tendencia analistas | mejorando | 185 | -2.42 EUR | 5% | 46% |
| tendencia analistas | estable | 138 | -2.87 EUR | 7% | 52% |
| tendencia analistas | empeorando | 16 | -2.66 EUR | 6% | 56% |
| regimen de mercado | neutro | 182 | -2.05 EUR | 8% | 45% |
| regimen de mercado | favorable | 115 | -3.36 EUR | 3% | 59% |
| regimen de mercado | adverso | 109 | -2.23 EUR | 4% | 39% |
| catalizador | con catalizador | 16 | -1.90 EUR | 6% | 38% |
| catalizador | sin catalizador | 390 | -2.49 EUR | 5% | 48% |

### Que factor separa mas

Diferencia entre el grupo alto y el bajo. Positivo = mas valor
es mejor. Negativo = el factor esta al reves y penaliza acertar.

| Factor | Bajo | Alto | Diferencia |
|---|---|---|---|
| potencial hasta objetivo | -2.68 | -2.03 | **+0.65 EUR** |
| fuerza relativa | -2.64 | -2.36 | **+0.27 EUR** |
| dispersion | -2.44 | -2.21 | **+0.23 EUR** |
| liquidez | -2.62 | -2.44 | **+0.19 EUR** |
| puesto en el ranking | -2.31 | -2.27 | **+0.03 EUR** |
| % compra fuerte | -2.69 | -2.72 | **-0.03 EUR** |
| RSI | -2.19 | -2.50 | **-0.31 EUR** |
| momentum 30d | -2.19 | -2.74 | **-0.55 EUR** |
| volumen relativo | -2.17 | -2.81 | **-0.64 EUR** |
| nota global | -1.72 | -2.37 | **-0.65 EUR** |
| distancia max 52s | -1.93 | -3.05 | **-1.12 EUR** |
| volatilidad | -1.86 | -3.17 | **-1.31 EUR** |

Los de arriba merecen MAS peso; los de abajo, menos o al reves.
