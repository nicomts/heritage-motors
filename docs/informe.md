# Resumen Ejecutivo

Heritage Motors necesita decidir cuándo y cuánto pedir de sus componentes más importantes, y qué tamaño debe tener su nuevo almacén central.

**Qué se hizo**

- **Demanda:** a partir de las ventas de enero de 2003 a mayo de 2005, se estima que en los próximos 12 meses se pedirán 32.635 autos: 20.205 Clásicos y 12.430 Vintage. El pronóstico tiene en cuenta que las ventas suben cada año y que noviembre es siempre el mes más fuerte.
- **Componentes críticos:** de los 11 componentes, 6 concentran el 81% del dinero que se gasta en piezas. Son los que conviene controlar con más cuidado, y el análisis se centra en ellos.
- **Incertidumbre:** la demanda de todos los componentes varía mucho de un mes a otro. Por eso es necesario mantener un stock extra de reserva (stock de seguridad) para no quedarse sin piezas.

**Dos formas de reponer el inventario**

Para los 6 componentes críticos se compararon dos políticas. El costo que se muestra es el costo total anual, que suma tres partes: hacer los pedidos, guardar las piezas en el almacén y los faltantes. Un faltante ocurre cuando se agota una pieza y el cliente debe esperar. Se supone que cada faltante le cuesta a la empresa el 5% del precio del auto, que es el descuento que se le da al cliente por la demora.

- **Política A:** calcula, para cada componente, cuánto pedir y cuándo hacerlo para que el costo total sea el más bajo posible.
- **Política B:** pide cantidades más chicas y más seguido, y mantiene un stock de reserva que alcanza para cubrir la demanda el 95% de las veces.

| | Política A | Política B |
|---|---:|---:|
| Costo total anual | $10,4 millones | $51,4 millones |
| Pedidos sin faltantes | 99,1% a 99,8% | 95% |
| Pedidos por año (por componente) | 68 a 95 | 204 a 249 |
| Espacio de almacén necesario | 9.708 m³ | 5.537 m³ |
| Cambio del costo si el faltante cuesta 30% menos o 30% más | −3,5% a +2,5% | −26,5% a +26,5% |

La política B sale mucho más cara porque hace muchos pedidos chicos y, aun con su stock de reserva, sufre faltantes en más de 10 pedidos por año en cada componente. Además, su costo depende mucho del valor que se le asigne al faltante, que es el dato más difícil de estimar. En cambio, el costo de la A casi no cambia aunque ese valor se equivoque en un 30%.

**Recomendaciones**

- **Política:** adoptar la A. Cuesta casi cinco veces menos que la B, tiene menos faltantes y no depende de una estimación precisa del costo de un faltante.
- **Almacén:** 11.000 m³ para los 6 componentes críticos. La política A necesita 9.708 m³, y el tamaño propuesto también alcanza si la demanda resulta un 15% más incierta de lo previsto. Este espacio no incluye los otros 5 componentes, que requieren lugar adicional.

# Análisis Preliminar

## 1. Serie de demanda

Criterios para armar la serie:

- **Líneas:** solo Classic Cars y Vintage Cars, las dos del caso.
- **Pedidos:** se excluyen solo los cancelados. La demanda es lo que pidió el cliente, se haya despachado o no.
- **Unidad:** un auto es una unidad de `QUANTITYORDERED`, según indicó la cátedra.
- **Período:** mensual, que es la agregación más fina sin períodos sin demanda.

La serie tiene 29 meses, de enero de 2003 a mayo de 2005, y 54.108 autos: 33.499 Clásicos y 20.609 Vintage.

![Figura 1. Autos pedidos por mes, por línea.](../outputs/serie_mensual.png)

La serie tiene un pico en noviembre de unos 6.000 autos, en los dos años. La tendencia es creciente: 2004 tuvo un 24% más de autos que 2003. La mezcla varía: los Clásicos son el 62% del total, pero mes a mes van del 29% al 78%.

## 2. Pronóstico

Se pronostica la demanda total y se reparte entre las líneas con las proporciones históricas: 61,9% Clásicos y 38,1% Vintage.

**Tabla 1.** Error del pronóstico de un mes, de enero de 2004 a mayo de 2005, con constantes de 0,1.

| Modelo | RMSE (autos) | MAPE |
|---|---:|---:|
| Media móvil, 3 meses | 1.352 | 53,3% |
| Media móvil, 6 meses | 1.436 | 63,3% |
| Media móvil, 12 meses | 1.124 | 39,0% |
| Suavizado exponencial | 1.195 | 38,0% |
| Holt | 1.243 | 60,0% |
| Winters multiplicativo | 400 | 19,3% |
| Winters aditivo | 411 | 21,6% |

Winters erra unas tres veces menos que los otros modelos, porque es el único que tiene en cuenta la estacionalidad.

Se eligió la versión aditiva, en la que el pico es una cantidad fija de autos y no un porcentaje del nivel. Coincide con los datos: el año creció un 24%, pero noviembre se mantuvo (6.009 autos en 2003 y 5.974 en 2004). Además, ajustada solo con 2003 y 2004, la aditiva pronostica mejor enero a mayo de 2005: 8.874 autos, contra 8.402 de la multiplicativa y 9.716 reales.

**Constantes:** el optimizador da α = β = γ = 0, un modelo que no se actualiza con datos nuevos y que la cátedra desaconsejó. Entre 0,1, 0,2 y 0,3, el rango que sugiere la bibliografía, se eligió 0,1 por tener el menor RMSE (401, contra 454 y 515).

**Resultado:** la demanda anual es la suma del pronóstico de junio de 2005 a mayo de 2006. El desvío es el RMSE del error de pronóstico, que estima su desviación estándar. El de cada línea se mide contra la venta real de esa línea.

**Tabla 2.** Demanda anual y desvío del error mensual.

| Línea | Demanda anual (autos) | Desvío mensual (autos) |
|---|---:|---:|
| Clásicos | 20.205 | 320 |
| Vintage | 12.430 | 152 |
| Total | 32.635 | 401 |

![Figura 2. Demanda real y pronóstico con Winters aditivo, α = β = γ = 0,1.](../outputs/pronostico.png)

## 3. ABC y XYZ

Para cada componente se calculan dos valores:

- **Demanda anual:** la demanda de su línea × uso por auto. Los componentes de las dos líneas usan la demanda total.
- **Valor de uso anual:** la demanda anual × costo unitario.

Clase A agrupa los componentes hasta el 80% del valor acumulado, B hasta el 95% y C el resto. El XYZ usa el coeficiente de variación (CV) de la demanda mensual: X por debajo del 20%, Y entre 20% y 50%, y Z por encima del 50%.

**Tabla 3.** Clasificación ABC y XYZ.

| Componente | Línea | Demanda anual (unidades) | Valor de uso (millones de $) | % acumulado | ABC | CV | XYZ |
|---|---|---:|---:|---:|:---:|---:|:---:|
| Carrocería Artesanal de Época | Vintage | 12.430 | 186,4 | 16,7% | A | 69,6% | Z |
| Motor de Alto Rendimiento V8 | Clásico | 20.205 | 181,8 | 32,9% | A | 75,0% | Z |
| Motor de Cilindros en Línea Raro | Vintage | 12.430 | 149,2 | 46,3% | A | 69,6% | Z |
| Carrocería Estándar (Fibra) | Clásico | 20.205 | 131,3 | 58,0% | A | 75,0% | Z |
| Tapicería de Cuero Premium | Ambas | 32.635 | 130,5 | 69,7% | A | 71,7% | Z |
| Juego de Llantas Vintage Espec. | Vintage | 49.720 | 124,3 | 80,8% | A | 69,6% | Z |
| Transmisión de 5 Velocidades | Ambas | 32.635 | 114,2 | 91,0% | B | 71,7% | Z |
| Cubiertas de Alta Gama (Neumáticos) | Ambas | 130.538 | 32,6 | 93,9% | B | 71,7% | Z |
| Llantas Regulares Cromados | Clásico | 80.818 | 32,3 | 96,8% | B | 75,0% | Z |
| Sistema de Inyección Electrónica | Clásico | 20.205 | 24,2 | 99,0% | C | 75,0% | Z |
| Set de Carburadores Dobles | Vintage | 12.430 | 11,2 | 100,0% | C | 69,6% | Z |

![Figura 3. Porcentaje del valor de uso anual por componente y clase.](../outputs/abc_componentes.png)

Seis componentes son clase A y juntan el 81% del valor; con un corte de 75%, son los mismos. A ellos se aplican los modelos de inventario.

Todos los componentes son Z, y con el criterio del apunte la demanda es probabilística no estacionaria. Por eso se usan modelos probabilísticos con stock de seguridad. Ese stock se calcula con el error de pronóstico y no con el CV, porque el CV incluye el pico de noviembre, que el pronóstico ya anticipa.

## 4. Parámetros de riesgo

- **Costo de pedido y de mantener:** K = $300 por pedido, y c1 = 20% del costo unitario por año.
- **Costo de agotamiento:** c2 = 5% del precio del auto, que es el descuento al cliente por la demora. El precio de un auto es `SALES / QUANTITYORDERED × 1000`, según indicó la cátedra, en promedio por línea: $115.238 para Clásicos, $90.499 para Vintage y $105.815 para las dos líneas, que se usa para la tapicería. En las llantas vintage se divide por 4, porque el descuento es por auto y cada auto lleva cuatro llantas.
- **Desvío mensual:** el de la línea del componente (Tabla 2) × uso por auto.
- **Demanda durante el lead time:** se supone normal, con E[x] = d · L y σx = σ · √L. La demanda mensual es d = D / 12, y L es el lead time en meses (semanas × 12 / 52).

**Tabla 4.** Parámetros de los componentes clase A (K = $300).

| Componente | D anual | c1 ($/año) | c2 ($) | σ mensual | L (meses) | E[x] | σx |
|---|---:|---:|---:|---:|---:|---:|---:|
| Carrocería Artesanal de Época | 12.430 | 3.000 | 4.525 | 152 | 2,31 | 2.390 | 231 |
| Motor de Alto Rendimiento V8 | 20.205 | 1.800 | 5.762 | 320 | 1,38 | 2.331 | 377 |
| Motor de Cilindros en Línea Raro | 12.430 | 2.400 | 4.525 | 152 | 2,77 | 2.868 | 253 |
| Carrocería Estándar (Fibra) | 20.205 | 1.300 | 5.762 | 320 | 0,92 | 1.554 | 308 |
| Tapicería de Cuero Premium | 32.635 | 800 | 5.291 | 401 | 1,85 | 5.021 | 545 |
| Juego de Llantas Vintage Espec. | 49.720 | 500 | 1.131 | 608 | 1,15 | 4.781 | 653 |

Los seis componentes cumplen la condición q̃ ≥ q̂ de Hadley-Whitin, así que la política óptima por costos tiene solución para todos.

## 5. Limitaciones

- **Pocos datos:** la serie tiene solo 29 meses, con dos noviembres.
- **Posible subestimación:** el modelo se quedó un 9% corto en enero a mayo de 2005, así que la demanda anual puede estar subestimada.
- **Reparto fijo:** la demanda de cada línea sale de proporciones fijas, pero la mezcla varía mes a mes.
- **Supuestos:** la demanda durante el lead time es normal, el error de un mes no depende del de otros meses, y un mes tiene 52/12 semanas.

# Modelos

Las dos políticas usan el modelo probabilístico de revisión continua: cuando el inventario baja hasta el punto de reorden SR, se pide una cantidad q. El costo total esperado por año suma el costo de pedir, el de mantener el inventario y el de los faltantes:

CTE(q, SR) = K·D / q + c1·(q / 2 + SR − E[x]) + c2·D / q · S(SR)

donde S(SR) es la cantidad faltante esperada en cada ciclo, y SR − E[x] es el stock de seguridad (SS).

## 1. Política A: óptima por costos

Los valores de q y SR que minimizan el CTE se calcularon con el algoritmo de Hadley-Whitin: arranca con el EOQ clásico y alterna el cálculo de SR y de q hasta que SR se estabiliza, en 13 a 15 iteraciones. Antes de aplicarlo, se verificó con el ejemplo del apunte de la cátedra, con el que da los mismos resultados.

## 2. Política B: nivel de servicio del 95%

- **q:** el EOQ clásico.
- **SR:** el que deja un 5% de probabilidad de faltante en cada ciclo (α = 0,05): SR = E[x] + 1,645 · σx.
- **CTE:** con la misma función que la política A, para que las dos se comparen con el mismo costo.

**Tabla 5.** Comparación de las políticas por componente (q y SS en unidades; CTE en miles de $ por año).

| Componente | q A | q B | SS A | SS B | Nivel de servicio A | CTE A | CTE B |
|---|---:|---:|---:|---:|---:|---:|---:|
| Carrocería Artesanal de Época | 169 | 50 | 546 | 380 | 99,1% | 2.145 | 6.727 |
| Motor de Alto Rendimiento V8 | 259 | 82 | 999 | 620 | 99,6% | 2.266 | 12.434 |
| Motor de Cilindros en Línea Raro | 184 | 56 | 611 | 416 | 99,2% | 1.907 | 6.460 |
| Carrocería Estándar (Fibra) | 225 | 97 | 864 | 506 | 99,8% | 1.415 | 8.535 |
| Tapicería de Cuero Premium | 379 | 156 | 1.591 | 896 | 99,8% | 1.576 | 13.409 |
| Juego de Llantas Vintage Espec. | 524 | 244 | 1.697 | 1.074 | 99,5% | 1.110 | 3.799 |
| **Total** | | | **6.307** | **3.891** | | **10.418** | **51.363** |

## 3. Nivel de servicio de la política A

El nivel de servicio es la probabilidad de no tener faltantes en un ciclo, P(x < SR). Con la política A va de 99,1% a 99,8%, más que el 95% de la B: como un faltante cuesta el 5% del precio de un auto, a la A le conviene tener más stock de seguridad.

**Tabla 6.** Pedidos y faltantes por año, por componente.

| | Política A | Política B |
|---|---:|---:|
| Pedidos por año | 68 a 95 | 204 a 249 |
| Probabilidad de faltante por ciclo | 0,2% a 0,9% | 5% |
| Ciclos con faltante por año | 0,2 a 0,7 | 10,2 a 12,5 |

La política B sale tan cara porque el EOQ es chico y hace muchos pedidos por año. Con un 5% de faltante en cada ciclo, espera más de 10 ciclos con faltante por año en cada componente.

## 4. Capacidad de almacén

El inventario de cada componente llega a su máximo, q + SS, cuando entra un pedido. La capacidad mínima de cada política es la suma de (q + SS) × volumen de los seis componentes.

**Tabla 7.** Inventario máximo (unidades) y espacio necesario (m³).

| Componente | Volumen (m³/unidad) | Inventario máximo A | m³ A | Inventario máximo B | m³ B |
|---|---:|---:|---:|---:|---:|
| Carrocería Artesanal de Época | 4,00 | 715 | 2.860 | 429 | 1.718 |
| Motor de Alto Rendimiento V8 | 0,80 | 1.259 | 1.007 | 702 | 562 |
| Motor de Cilindros en Línea Raro | 0,90 | 795 | 715 | 472 | 424 |
| Carrocería Estándar (Fibra) | 3,50 | 1.088 | 3.808 | 603 | 2.110 |
| Tapicería de Cuero Premium | 0,50 | 1.970 | 985 | 1.053 | 526 |
| Juego de Llantas Vintage Espec. | 0,15 | 2.221 | 333 | 1.318 | 198 |
| **Total** | | | **9.708** | | **5.537** |

La política A necesita un 75% más de espacio que la B, porque pide de a más unidades y tiene más stock de seguridad. Las dos carrocerías ocupan dos tercios del espacio. Un almacén dimensionado para la B no alcanza para la A; uno dimensionado para la A sirve para las dos.

# Sensibilidad

## 1. Costo de agotamiento

Se varió c2 un 30% hacia abajo y hacia arriba. La política A se volvió a optimizar con cada c2. La B mantiene q y SR, que no dependen de c2, así que su nivel de servicio sigue en 95% y solo cambia su CTE.

**Tabla 8.** CTE total y nivel de servicio según el costo de agotamiento.

| Escenario | CTE A (millones de $) | Cambio | Nivel de servicio A | CTE B (millones de $) | Cambio |
|---|---:|---:|---:|---:|---:|
| c2 −30% | 10,06 | −3,5% | 98,7% a 99,7% | 37,74 | −26,5% |
| c2 base | 10,42 | — | 99,1% a 99,8% | 51,36 | — |
| c2 +30% | 10,67 | +2,5% | 99,3% a 99,9% | 64,98 | +26,5% |

![Figura 4. CTE anual de las dos políticas según el costo de agotamiento.](../outputs/sensibilidad_c2.png)

El CTE de la política A casi no cambia, porque la política se ajusta: con un c2 más alto aumenta el stock de seguridad y bajan los faltantes. El de la B cambia casi en la misma proporción que c2, porque la mayor parte de su costo son los faltantes.

## 2. Incertidumbre

Se aumentó un 15% el desvío de la demanda durante el lead time y se recalcularon las dos políticas.

**Tabla 9.** Efecto de un aumento del 15% en la incertidumbre.

| | Base | σ +15% | Cambio |
|---|---:|---:|---:|
| Stock de seguridad A (unidades) | 6.307 | 7.148 | +13,3% |
| Stock de seguridad B (unidades) | 3.891 | 4.475 | +15,0% |
| CTE A (millones de $) | 10,42 | 11,78 | +13,1% |
| CTE B (millones de $) | 51,36 | 58,95 | +14,8% |
| Almacén A (m³) | 9.708 | 10.977 | +13,1% |
| Almacén B (m³) | 5.537 | 6.253 | +12,9% |

Con más incertidumbre, las dos políticas necesitan más stock de seguridad para no tener más faltantes. En la B el SS sube exactamente un 15%, porque es 1,645 · σx. La A lo sube un 13% y mantiene su nivel de servicio entre 99,0% y 99,8%.

# Conclusiones

**Política recomendada: A, óptima por costos.**

- **Costo:** $10,4 millones por año, casi cinco veces menos que la B.
- **Servicio:** más de 99% de los ciclos sin faltantes, contra 95% de la B.
- **Robustez:** con c2 ±30% su CTE cambia menos de 3,5%, contra 26,5% de la B. Con un 15% más de incertidumbre, su CTE sube un 13%, contra casi 15% de la B.

**Almacén recomendado: 11.000 m³** para los seis componentes clase A. La política A necesita 9.708 m³ y, con un 15% más de incertidumbre, 10.977 m³; los 11.000 m³ cubren ese escenario.

**Limitaciones:**

- **Solo componentes clase A:** el almacén propuesto no incluye los componentes B y C, que necesitan espacio adicional.
- **Inventario máximo esperado:** q + SS es un valor esperado. Como q es mucho menor que la demanda durante el lead time, hay varios pedidos en camino a la vez, y en un ciclo de baja demanda el inventario puede superar ese valor.
- **Datos:** los resultados heredan las limitaciones del pronóstico (sección 5 del Análisis Preliminar), en especial los 29 meses de datos.
