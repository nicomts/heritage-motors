# Resumen simple de los notebooks

## 01 · Serie de demanda

- Se filtró el dataset: solo `Classic Cars` y `Vintage Cars`, sin pedidos `Cancelled`, ya que un pedido cancelado no consume componentes, mientras que uno en proceso, retenido o en disputa sí es demanda. No se filtra solo por `Shipped`, porque descartar los pedidos no despachados subestimaría la demanda de los últimos meses.
- Se contaron autos (unidades de `QUANTITYORDERED`), no filas (una fila puede tener varios autos).
- Se armó la serie mensual por línea (29 meses, 54.108 autos).
- Se calculó el precio como `SALES / QUANTITYORDERED`, porque `PRICEEACH` está topeado en 100.

Qué se obtuvo:

- Serie de 29 meses: Clásicos 33.499 autos, Vintage 20.609, Total 54.108.
- Pico en noviembre (~6.000 autos en ambos años).
- Tendencia creciente: 2004 +24% vs 2003; ene-may 2005 +42% vs ene-may 2004.
- Clásicos son 61-63% de la demanda anual, pero mes a mes varían entre 29% y 78%.

![Serie mensual de demanda](../outputs/serie_mensual.png)

## 02 · Pronóstico

- Se compararon media móvil, suavizado exponencial, Holt y Winters.
- Se eligió Winters aditivo, el que menos erra (RMSE ~400 contra 1.100-1.450 de los demás), con α = β = γ = 0,1.
  - Se comparó Winters aditivo contra multiplicativo con datos reales (ene-may 2005), y la versión aditiva se acercó más.
  - Para las constantes, la librería `statsmodels` dio como valor óptimo α = β = γ = 0, pero la bibliografía sugiere un valor entre 0,1 y 0,3. Entre esos, 0,1 tiene el menor RMSE.
- Se pronosticó el total de los próximos 12 meses: 32.635 autos.
- Se repartió entre Clásicos (61,9%) y Vintage (38,1%) con la proporción histórica.
- Se calculó el desvío del error de pronóstico del total y de cada línea.

Qué se obtuvo:

- Demanda anual (jun-2005 a may-2006): 32.635 autos. Clásicos 20.205 y Vintage 12.430.
- Desvío del error mensual (RMSE): total 401 autos, Clásicos 320, Vintage 152.
- Winters aditivo erra ~400 autos contra 1.100-1.450 de los otros modelos.
- Limitación: con solo 29 meses y dos noviembres, el modelo pudo quedarse corto.
  - Ajustado solo con 2003-2004, el modelo predijo 8.874 autos para ene-may 2005 y se vendieron 9.716 (el pronóstico quedó ~9% abajo).
  - Esos meses crecieron +42% contra el mismo período de 2004, y el año completo 2004 había crecido solo +24%. El modelo aprendió un crecimiento más lento que el real.
  - Con constantes de 0,1 el modelo se adapta despacio a los cambios, así que tarda en reflejar una aceleración.
  - Por eso el pronóstico anual (32.635) podría estar algo bajo.

![Pronóstico a 12 meses](../outputs/pronostico.png)

## 03 · ABC, XYZ y parámetros

- Se calculó la demanda anual de cada uno de los 11 componentes (demanda de la línea × uso por auto).
- ABC por valor de uso (cortes 80% / 95%): 6 componentes clase A.
- XYZ por coeficiente de variación (CV mensual de la línea de cada componente): X con CV < 20%, Y entre 20% y 50%, Z con CV > 50%. El 20% es el límite del apunte para tratar la demanda como determinística; el 50% es criterio propio.
- Resultado XYZ: todos Z (CV: Clásicos 75,0%, Vintage 69,6%, Total 71,7%), o sea demanda muy variable.
- Para los 6 clase A se calcularon K, c1, c2, el desvío y la demanda durante el lead time (E[x] y σx).

Qué se obtuvo:

- Clase A (81% del valor): carrocería artesanal, motor V8, motor en línea, carrocería estándar, tapicería y llantas vintage.
- Clase B (16%): transmisión, cubiertas y llantas regulares.
- Clase C (3%): inyección y carburadores.
- Parámetros de los 6 clase A (K = $300 para todos; c1 en $ por unidad por año, c2 en $ por unidad faltante, σ mensual y L en meses; E[x] y σx en unidades):

| Componente | D anual | c1 | c2 | σ mensual | L | E[x] | σx |
|---|---|---|---|---|---|---|---|
| Carrocería Artesanal de Época | 12.430 | 3.000 | 4.525 | 152 | 2,31 | 2.390 | 231 |
| Motor de Alto Rendimiento V8 | 20.205 | 1.800 | 5.762 | 320 | 1,38 | 2.331 | 377 |
| Motor de Cilindros en Línea Raro | 12.430 | 2.400 | 4.525 | 152 | 2,77 | 2.868 | 253 |
| Carrocería Estándar (Fibra) | 20.205 | 1.300 | 5.762 | 320 | 0,92 | 1.554 | 308 |
| Tapicería de Cuero Premium | 32.635 | 800 | 5.291 | 401 | 1,85 | 5.021 | 545 |
| Juego de Llantas Vintage Espec. (×4) | 49.720 | 500 | 1.131 | 608 | 1,15 | 4.781 | 653 |

![ABC de componentes](../outputs/abc_componentes.png)

## 04 · Políticas, almacén y sensibilidad

La idea: para cada uno de los 6 componentes clase A hay que decidir **cuánto pedir cada vez (q)** y **en qué nivel de stock hacer el pedido (SR)**. Se compararon dos formas de decidirlo.

- **Política A (la más barata):** busca el q y el SR que dan el menor costo total al año.
- **Política B (servicio del 95%):** pide el lote clásico (EOQ, el que equilibra pedir y guardar) y deja un stock de seguridad para que solo en 5% de los pedidos falte stock mientras llega la mercadería.
- Para cada política se calculó el costo total al año, qué tan seguido se queda sin stock y cuánto espacio de almacén necesita.
- El espacio de almacén se calculó con el stock máximo de cada componente (lote + stock de seguridad) por su volumen.

Qué se obtuvo:

- **Costo:** A cuesta ~$10,4 M al año y B ~$51,4 M (casi 5 veces más).
  - B sale mucho más cara porque, al pedir lotes chicos, hace entre 204 y 249 pedidos al año por componente (A hace entre ~68 y ~95), y cada uno tiene 5% de riesgo de faltante. Eso da 10 a 12 faltantes al año por componente; A tiene entre 0,2 y 0,7.
- **Servicio:** A casi nunca se queda sin stock (99,1% a 99,8% de los pedidos sin faltante); B tiene 95%.
- **Almacén:** A necesita 9.708 m³ y B 5.537 m³. A guarda más porque pide lotes más grandes y tiene más stock de seguridad.

| Componente | Lote A | Lote B | Costo A (miles $/año) | Costo B (miles $/año) |
|---|---|---|---|---|
| Carrocería Artesanal de Época | 169 | 50 | 2.145 | 6.727 |
| Motor de Alto Rendimiento V8 | 259 | 82 | 2.266 | 12.434 |
| Motor de Cilindros en Línea Raro | 184 | 56 | 1.907 | 6.460 |
| Carrocería Estándar (Fibra) | 225 | 97 | 1.415 | 8.535 |
| Tapicería de Cuero Premium | 379 | 156 | 1.576 | 13.409 |
| Juego de Llantas Vintage Espec. | 524 | 244 | 1.110 | 3.799 |
| **Total** | | | **10.418** | **51.363** |

**Sensibilidad:** se probó qué pasa si los datos no son exactos.

- Si el costo de faltante (c2) cambia ±30%, A casi no se mueve (±3%) y B cambia ±26%.
- Si la incertidumbre de la demanda sube 15%, A cuesta 13% más y B 15% más. El almacén de A pasa a 10.977 m³.

![Sensibilidad a c2](../outputs/sensibilidad_c2.png)

**Recomendación:** política A, porque es casi 5 veces más barata, da mejor servicio y casi no depende de c2. Almacén de 11.000 m³ para los clase A (lo que necesita A con 15% más de incertidumbre, redondeado hacia arriba).
