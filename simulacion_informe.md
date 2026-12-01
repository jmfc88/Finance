# Simulacion en paralelo

Actualizado: 2026-12-01 09:57 · dia 100 de ejecucion
Proxima revision de ponderacion en 5 dias.

- Operaciones cerradas: **409**
- Operaciones abiertas: 60

## Como acabaron

| Estado | Ops | % del total | Media |
|---|---|---|---|
| top | 4 | 1% | +16.71 EUR |
| beneficio | 18 | 4% | +8.53 EUR |
| flojo | 175 | 43% | +1.32 EUR |
| plano | 20 | 5% | -1.81 EUR |
| perdida | 105 | 26% | -7.31 EUR |
| nefasta | 87 | 21% | -7.45 EUR |

## Por tramo del ranking

| Franja | Ops | Media neta | Con 5 EUR+ | Llegaron al suelo | Sesiones |
|---|---|---|---|---|---|---|
| 1-10 | 81 | -2.15% | 5/81 (6%) | 16/81 | 9 |
| 11-20 | 104 | -2.49% | 8/104 (8%) | 17/104 | 9 |
| 21-30 | 224 | -2.53% | 9/224 (4%) | 37/224 | 8 |

## Contra el indice

Lo unico que dice si la seleccion vale. Perder un 2% con el indice
cayendo un 4% es GANARLE al mercado; perderlo con el indice subiendo
un 3% es un desastre. El numero suelto no significa nada.

| Franja | Ops | Operacion | Indice | Diferencia | Ganan al indice |
|---|---|---|---|---|---|
| 1-10 | 36 | -1.64% | -0.82% | **-0.82%** | 13/36 (36%) |
| 11-20 | 54 | -1.42% | -0.71% | **-0.70%** | 27/54 (50%) |
| 21-30 | 133 | -1.12% | -0.30% | **-0.82%** | 63/133 (47%) |

**En conjunto:** -1.28% de media frente a -0.49% del indice, una diferencia de **-0.79%**. 103 de 223 operaciones (46%) batieron a su indice.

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
| escalera + stop vol x4 | -0.82% | 200 | -164.00 EUR | 16/200 | -10.91 EUR |
| trailing pegado (3%) | -1.44% | 154 | -221.53 EUR | 20/154 | -10.00 EUR |
| escalera + stop vol x2.5 | -1.56% | 230 | -358.23 EUR | 14/230 | -10.63 EUR |
| escalera + stop vol x3 | -1.70% | 225 | -381.48 EUR | 14/225 | -12.76 EUR |
| LA REAL (escalera 25/08) | -2.45% | 409 | -1000.27 EUR | 22/409 | -8.08 EUR |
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

- Media neta: **-2.45%**
- Aciertos (>= 5 EUR limpios): 22/409 (5%)
- Resultado acumulado ficticio: -1000.27 EUR sobre 409 x 100 EUR

## Analisis por factor

Cada factor se parte en tres grupos segun su valor y se compara como
acabaron. Si el grupo ALTO no va mejor que el BAJO, ese factor no
predice; si va peor, esta restando.

| Factor | Grupo | Ops | Media | Buenas | Malas |
|---|---|---|---|---|---|---|
| nota global | bajo | 136 | -1.63 EUR | 4% | 35% |
| nota global | medio | 136 | -3.36 EUR | 4% | 54% |
| nota global | alto | 137 | -2.35 EUR | 7% | 52% |
| puesto en el ranking | bajo | 136 | -2.31 EUR | 6% | 49% |
| puesto en el ranking | medio | 136 | -2.78 EUR | 6% | 50% |
| puesto en el ranking | alto | 137 | -2.25 EUR | 4% | 42% |
| potencial hasta objetivo | bajo | 136 | -2.65 EUR | 5% | 46% |
| potencial hasta objetivo | medio | 136 | -2.75 EUR | 4% | 49% |
| potencial hasta objetivo | alto | 137 | -1.94 EUR | 7% | 45% |
| dispersion | bajo | 136 | -2.39 EUR | 6% | 50% |
| dispersion | medio | 136 | -2.83 EUR | 4% | 48% |
| dispersion | alto | 137 | -2.12 EUR | 6% | 43% |
| % compra fuerte | bajo | 128 | -2.66 EUR | 4% | 46% |
| % compra fuerte | medio | 128 | -1.88 EUR | 7% | 45% |
| % compra fuerte | alto | 130 | -2.76 EUR | 5% | 48% |
| momentum 30d | bajo | 136 | -2.16 EUR | 7% | 46% |
| momentum 30d | medio | 136 | -2.46 EUR | 7% | 48% |
| momentum 30d | alto | 137 | -2.71 EUR | 3% | 47% |
| fuerza relativa | bajo | 136 | -2.68 EUR | 6% | 52% |
| fuerza relativa | medio | 136 | -2.32 EUR | 7% | 46% |
| fuerza relativa | alto | 137 | -2.34 EUR | 4% | 43% |
| RSI | bajo | 136 | -2.17 EUR | 7% | 46% |
| RSI | medio | 136 | -2.70 EUR | 7% | 51% |
| RSI | alto | 137 | -2.47 EUR | 3% | 44% |
| volumen relativo | bajo | 130 | -2.01 EUR | 9% | 46% |
| volumen relativo | medio | 130 | -2.47 EUR | 3% | 45% |
| volumen relativo | alto | 132 | -2.78 EUR | 4% | 46% |
| volatilidad | bajo | 130 | -1.84 EUR | 7% | 39% |
| volatilidad | medio | 130 | -2.20 EUR | 6% | 44% |
| volatilidad | alto | 132 | -3.21 EUR | 3% | 54% |
| liquidez | bajo | 130 | -2.49 EUR | 5% | 47% |
| liquidez | medio | 130 | -2.35 EUR | 5% | 45% |
| liquidez | alto | 132 | -2.41 EUR | 5% | 45% |
| distancia max 52s | bajo | 130 | -1.91 EUR | 6% | 42% |
| distancia max 52s | medio | 130 | -2.39 EUR | 5% | 46% |
| distancia max 52s | alto | 132 | -2.95 EUR | 5% | 48% |
| consenso | buy | 291 | -2.47 EUR | 5% | 46% |
| consenso | strong_buy | 118 | -2.39 EUR | 6% | 50% |
| tendencia tecnica | alcista | 202 | -2.75 EUR | 5% | 49% |
| tendencia tecnica | mixta | 116 | -2.69 EUR | 4% | 50% |
| tendencia tecnica | bajista | 91 | -1.45 EUR | 8% | 40% |
| tendencia analistas | mejorando | 185 | -2.42 EUR | 5% | 46% |
| tendencia analistas | estable | 140 | -2.81 EUR | 6% | 51% |
| tendencia analistas | empeorando | 16 | -2.66 EUR | 6% | 56% |
| regimen de mercado | neutro | 182 | -2.05 EUR | 8% | 45% |
| regimen de mercado | favorable | 115 | -3.36 EUR | 3% | 59% |
| regimen de mercado | adverso | 112 | -2.14 EUR | 4% | 38% |
| catalizador | con catalizador | 16 | -1.90 EUR | 6% | 38% |
| catalizador | sin catalizador | 393 | -2.47 EUR | 5% | 47% |

### Que factor separa mas

Diferencia entre el grupo alto y el bajo. Positivo = mas valor
es mejor. Negativo = el factor esta al reves y penaliza acertar.

| Factor | Bajo | Alto | Diferencia |
|---|---|---|---|
| potencial hasta objetivo | -2.65 | -1.94 | **+0.71 EUR** |
| fuerza relativa | -2.68 | -2.34 | **+0.34 EUR** |
| dispersion | -2.39 | -2.12 | **+0.27 EUR** |
| liquidez | -2.49 | -2.41 | **+0.08 EUR** |
| puesto en el ranking | -2.31 | -2.25 | **+0.06 EUR** |
| % compra fuerte | -2.66 | -2.76 | **-0.10 EUR** |
| RSI | -2.17 | -2.47 | **-0.31 EUR** |
| momentum 30d | -2.16 | -2.71 | **-0.55 EUR** |
| nota global | -1.63 | -2.35 | **-0.71 EUR** |
| volumen relativo | -2.01 | -2.78 | **-0.77 EUR** |
| distancia max 52s | -1.91 | -2.95 | **-1.04 EUR** |
| volatilidad | -1.84 | -3.21 | **-1.37 EUR** |

Los de arriba merecen MAS peso; los de abajo, menos o al reves.
