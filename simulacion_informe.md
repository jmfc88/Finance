# Simulacion en paralelo

Actualizado: 2026-12-22 00:33 · dia 121 de ejecucion
**Revision nº8 disponible.** Pega este informe en el chat para decidir la ponderacion.

- Operaciones cerradas: **492**
- Operaciones abiertas: 67

## Como acabaron

| Estado | Ops | % del total | Media |
|---|---|---|---|
| top | 6 | 1% | +17.71 EUR |
| beneficio | 27 | 5% | +8.71 EUR |
| flojo | 217 | 44% | +1.37 EUR |
| plano | 26 | 5% | -1.72 EUR |
| perdida | 124 | 25% | -7.23 EUR |
| nefasta | 92 | 19% | -7.49 EUR |

## Por tramo del ranking

| Franja | Ops | Media neta | Con 5 EUR+ | Llegaron al suelo | Sesiones |
|---|---|---|---|---|---|---|
| 1-10 | 95 | -2.20% | 5/95 (5%) | 18/95 | 9 |
| 11-20 | 122 | -2.25% | 9/122 (7%) | 22/122 | 9 |
| 21-30 | 275 | -1.85% | 19/275 (7%) | 55/275 | 9 |

## Contra el indice

Lo unico que dice si la seleccion vale. Perder un 2% con el indice
cayendo un 4% es GANARLE al mercado; perderlo con el indice subiendo
un 3% es un desastre. El numero suelto no significa nada.

| Franja | Ops | Operacion | Indice | Diferencia | Ganan al indice |
|---|---|---|---|---|---|
| 1-10 | 50 | -1.88% | -0.49% | **-1.40%** | 17/50 (34%) |
| 11-20 | 72 | -1.28% | -0.70% | **-0.58%** | 36/72 (50%) |
| 21-30 | 183 | -0.45% | -0.74% | **+0.30%** | 97/183 (53%) |

**En conjunto:** -0.88% de media frente a -0.69% del indice, una diferencia de **-0.19%**. 150 de 305 operaciones (49%) batieron a su indice.

La seleccion NO esta aportando: habria salido mejor comprar el
indice. Aqui si toca revisar la ponderacion del scoring.


**Como leerlo:** si la fila `top` no supera claramente a `media` y
`cola`, el score NO esta ordenando bien y hay que revisar los pesos.

## Por motivo de salida

- **plazo maximo**: 86 operaciones, media +0.36%

## Comparacion de reglas de salida

Todas sobre las MISMAS operaciones y los mismos dias.

| Regla | Media | Ops | Total | Aciertos | Peor |
|---|---|---|---|---|---|
| trailing pegado (3%) | -0.54% | 197 | -107.31 EUR | 29/197 | -10.00 EUR |
| escalera + stop vol x4 | -0.61% | 275 | -168.50 EUR | 25/275 | -10.91 EUR |
| escalera + stop vol x2.5 | -1.59% | 312 | -496.25 EUR | 18/312 | -10.63 EUR |
| escalera + stop vol x3 | -1.64% | 307 | -502.19 EUR | 20/307 | -12.76 EUR |
| actual (8% / +5% / 5%) | -1.78% | 150 | -267.01 EUR | 22/150 | -10.00 EUR |
| arranca despues (+8%) | -1.85% | 138 | -255.09 EUR | 22/138 | -10.00 EUR |
| arranca antes (+3%) | -1.90% | 161 | -305.77 EUR | 22/161 | -10.00 EUR |
| LA REAL (escalera 25/08) | -2.02% | 492 | -991.77 EUR | 33/492 | -8.08 EUR |
| trailing suelto (7%) | -2.36% | 134 | -315.68 EUR | 20/134 | -10.00 EUR |
| sin trailing, solo stop | -2.64% | 126 | -333.05 EUR | 17/126 | -10.00 EUR |
| stop corto (5%) | -4.37% | 305 | -1332.11 EUR | 19/305 | -7.00 EUR |

**Como leerlo:** se ordena por MEDIA por operacion, que es lo unico
comparable: cada regla cierra un numero distinto de operaciones, asi
que la que mas aguanta acumula menos total aunque sea mejor. La
columna `Ops` dice sobre cuantas se calcula cada fila. Mira tambien
`Peor`: una regla que gana mas pero con caidas grandes puede no
compensar.

## Conjunto

- Media neta: **-2.02%**
- Aciertos (>= 5 EUR limpios): 33/492 (7%)
- Resultado acumulado ficticio: -991.77 EUR sobre 492 x 100 EUR

## Analisis por factor

Cada factor se parte en tres grupos segun su valor y se compara como
acabaron. Si el grupo ALTO no va mejor que el BAJO, ese factor no
predice; si va peor, esta restando.

| Factor | Grupo | Ops | Media | Buenas | Malas |
|---|---|---|---|---|---|---|
| nota global | bajo | 164 | -1.33 EUR | 7% | 34% |
| nota global | medio | 164 | -2.24 EUR | 7% | 46% |
| nota global | alto | 164 | -2.48 EUR | 6% | 52% |
| puesto en el ranking | bajo | 164 | -2.30 EUR | 6% | 50% |
| puesto en el ranking | medio | 164 | -1.91 EUR | 8% | 43% |
| puesto en el ranking | alto | 164 | -1.83 EUR | 6% | 38% |
| potencial hasta objetivo | bajo | 164 | -2.38 EUR | 6% | 43% |
| potencial hasta objetivo | medio | 164 | -2.44 EUR | 4% | 48% |
| potencial hasta objetivo | alto | 164 | -1.23 EUR | 10% | 40% |
| dispersion | bajo | 164 | -2.20 EUR | 7% | 48% |
| dispersion | medio | 164 | -1.94 EUR | 7% | 43% |
| dispersion | alto | 164 | -1.91 EUR | 6% | 40% |
| % compra fuerte | bajo | 155 | -1.76 EUR | 7% | 41% |
| % compra fuerte | medio | 155 | -1.91 EUR | 8% | 45% |
| % compra fuerte | alto | 156 | -2.36 EUR | 5% | 45% |
| momentum 30d | bajo | 164 | -2.00 EUR | 7% | 45% |
| momentum 30d | medio | 164 | -2.13 EUR | 9% | 46% |
| momentum 30d | alto | 164 | -1.92 EUR | 4% | 41% |
| fuerza relativa | bajo | 164 | -2.46 EUR | 6% | 50% |
| fuerza relativa | medio | 164 | -1.92 EUR | 9% | 43% |
| fuerza relativa | alto | 164 | -1.67 EUR | 5% | 38% |
| RSI | bajo | 164 | -1.97 EUR | 7% | 46% |
| RSI | medio | 164 | -2.12 EUR | 9% | 48% |
| RSI | alto | 164 | -1.96 EUR | 4% | 38% |
| volumen relativo | bajo | 158 | -1.46 EUR | 11% | 42% |
| volumen relativo | medio | 158 | -2.31 EUR | 3% | 43% |
| volumen relativo | alto | 159 | -2.16 EUR | 6% | 43% |
| volatilidad | bajo | 158 | -1.33 EUR | 8% | 35% |
| volatilidad | medio | 158 | -2.37 EUR | 6% | 46% |
| volatilidad | alto | 159 | -2.23 EUR | 6% | 47% |
| liquidez | bajo | 158 | -2.33 EUR | 6% | 46% |
| liquidez | medio | 158 | -1.34 EUR | 9% | 40% |
| liquidez | alto | 159 | -2.26 EUR | 6% | 43% |
| distancia max 52s | bajo | 158 | -1.32 EUR | 9% | 41% |
| distancia max 52s | medio | 158 | -1.95 EUR | 6% | 42% |
| distancia max 52s | alto | 159 | -2.66 EUR | 5% | 45% |
| consenso | buy | 351 | -2.18 EUR | 6% | 43% |
| consenso | strong_buy | 141 | -1.60 EUR | 8% | 45% |
| tendencia tecnica | alcista | 248 | -2.31 EUR | 6% | 44% |
| tendencia tecnica | mixta | 138 | -2.11 EUR | 7% | 46% |
| tendencia tecnica | bajista | 106 | -1.21 EUR | 9% | 40% |
| tendencia analistas | mejorando | 219 | -1.96 EUR | 7% | 44% |
| tendencia analistas | estable | 170 | -2.58 EUR | 6% | 49% |
| tendencia analistas | empeorando | 19 | -1.66 EUR | 11% | 47% |
| regimen de mercado | neutro | 204 | -2.02 EUR | 8% | 44% |
| regimen de mercado | adverso | 173 | -1.12 EUR | 8% | 34% |
| regimen de mercado | favorable | 115 | -3.36 EUR | 3% | 59% |
| catalizador | con catalizador | 17 | -1.74 EUR | 6% | 35% |
| catalizador | sin catalizador | 475 | -2.03 EUR | 7% | 44% |

### Que factor separa mas

Diferencia entre el grupo alto y el bajo. Positivo = mas valor
es mejor. Negativo = el factor esta al reves y penaliza acertar.

| Factor | Bajo | Alto | Diferencia |
|---|---|---|---|
| potencial hasta objetivo | -2.38 | -1.23 | **+1.15 EUR** |
| fuerza relativa | -2.46 | -1.67 | **+0.78 EUR** |
| puesto en el ranking | -2.30 | -1.83 | **+0.47 EUR** |
| dispersion | -2.20 | -1.91 | **+0.29 EUR** |
| momentum 30d | -2.00 | -1.92 | **+0.08 EUR** |
| liquidez | -2.33 | -2.26 | **+0.07 EUR** |
| RSI | -1.97 | -1.96 | **+0.00 EUR** |
| % compra fuerte | -1.76 | -2.36 | **-0.59 EUR** |
| volumen relativo | -1.46 | -2.16 | **-0.70 EUR** |
| volatilidad | -1.33 | -2.23 | **-0.91 EUR** |
| nota global | -1.33 | -2.48 | **-1.15 EUR** |
| distancia max 52s | -1.32 | -2.66 | **-1.34 EUR** |

Los de arriba merecen MAS peso; los de abajo, menos o al reves.
