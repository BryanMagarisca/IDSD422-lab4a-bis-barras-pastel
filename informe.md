# Informe — Barras y pastel: reporte para gerencia (Práctica 4a-bis)

**Para:** Gerencia de RetailAndina S.A. · **De:** Equipo de Business Intelligence · **Fecha:** 10/12/2026

## Resumen ejecutivo

Este informe compara los días-sucursal registrados y el volumen de ventas de RetailAndina S.A. durante el período del 28/09/2026 al 22/11/2026. La Sierra concentra más registros (168; 60 %), mientras que la Costa alcanza una venta media diaria superior (USD 2,212.4 frente a USD 1,588.0). La diferencia se explica porque la Sierra cuenta con tres sucursales y la Costa con dos. Esta comparación permite distinguir la cobertura de operación del rendimiento en dólares y orientar el seguimiento comercial.

## 1. Tablas de frecuencia

### Por región

| Región | Frecuencia absoluta | Frecuencia relativa |
|---|---:|---:|
| Sierra | 168 | 0.60 |
| Costa | 112 | 0.40 |
| **Total** | **280** | **1.00** |

### Por sucursal

| Sucursal | Frecuencia absoluta | Frecuencia relativa |
|---|---:|---:|
| Quito Norte | 56 | 0.20 |
| Quito Sur | 56 | 0.20 |
| Cuenca | 56 | 0.20 |
| Guayaquil Centro | 56 | 0.20 |
| Guayaquil Norte | 56 | 0.20 |
| **Total** | **280** | **1.00** |

Las frecuencias absolutas suman 280 y las relativas suman 1.00, por lo que ambas tablas cierran correctamente. La frecuencia de días mide la cantidad de registros diarios disponibles para cada región o sucursal. No representa el dinero vendido ni permite concluir, por sí sola, cuál tienda tiene un mejor rendimiento comercial.

## 2. Barras de días

<p align="center">
  <img src="figuras/barras_dias_region.png" alt="Días de venta registrados por región" width="480">
</p>

**Figura 1. Días de venta registrados por región.**

La Sierra reúne 168 días-sucursal registrados, equivalentes al 60 %, y la Costa 112, equivalentes al 40 %. El gráfico presenta un título descriptivo, identifica la región en el eje horizontal y los días registrados en el vertical; además, la escala comienza en cero.

<p align="center">
  <img src="figuras/barras_dias_sucursal.png" alt="Días de venta registrados por sucursal" width="480">
</p>

**Figura 2. Días de venta registrados por sucursal.**

Las cinco sucursales cuentan con 56 registros cada una, por lo que todas tienen la misma cobertura en el período analizado. Se utilizaron barras horizontales para facilitar la lectura de los nombres, con un eje expresado en días registrados y una escala que parte de cero.

## 3. Días vs. volumen

| Región | Días | % días | Ventas (USD) | % volumen | Venta media por día |
|---|---:|---:|---:|---:|---:|
| Sierra | 168 | 60.0 % | 266,792 | 51.8 % | 1,588.0 |
| Costa | 112 | 40.0 % | 247,784 | 48.2 % | 2,212.4 |
| **Total** | **280** | **100.0 %** | **514,576** | **100.0 %** | **1,837.8** |

La Sierra tiene más días registrados: 168 frente a 112 de la Costa. Sin embargo, la Costa presenta una venta media por día mayor, con USD 2,212.4 frente a USD 1,588.0. No coinciden porque la cantidad de días mide registros de operación, mientras que el promedio diario mide los dólares vendidos por registro. La Sierra suma más días porque agrupa tres sucursales, mientras que la Costa reúne dos.

## 4. Barras de volumen

<p align="center">
  <img src="figuras/barras_volumen_region.png" alt="Ventas totales por región" width="480">
</p>

**Figura 3. Ventas totales por región.**

La Sierra registra USD 266,792 en ventas acumuladas y la Costa USD 247,784, una diferencia de USD 19,008 a favor de la Sierra. Las barras muestran los montos en dólares, incluyen un título que identifica el período y utilizan una escala desde cero para representar las magnitudes.

<p align="center">
  <img src="figuras/barras_volumen_sucursal.png" alt="Ventas totales por sucursal" width="480">
</p>

**Figura 4. Ventas totales por sucursal.**

Guayaquil Centro registra el mayor volumen (USD 130,917), seguida de Guayaquil Norte (USD 116,867), Quito Norte (USD 108,537), Quito Sur (USD 85,784) y Cuenca (USD 72,471). Las sucursales están ordenadas por ventas para identificar rápidamente las de mayor y menor volumen; las barras horizontales permiten leer sus nombres con claridad y comparar los importes en dólares.

## 5. Pasteles

### Pastel por región

<p align="center">
  <img src="figuras/pastel_dias_region.png" alt="Proporción de días por región" width="350">
</p>

La Sierra representa el 60 % de los días registrados y la Costa el 40 %. El pastel es fácil de interpretar porque solo contiene dos categorías, pero presenta la misma proporción que las barras de la Figura 1; por tanto, no añade información nueva y las barras permiten comparar mejor las cantidades.

### Pastel por sucursal

<p align="center">
  <img src="figuras/pastel_volumen_sucursal.png" alt="Participación de ventas por sucursal" width="380">
</p>

Guayaquil Centro aporta el 25.4 % del volumen total, Guayaquil Norte el 22.7 %, Quito Norte el 21.1 %, Quito Sur el 16.7 % y Cuenca el 14.1 %. Comparar cinco sectores circulares dificulta distinguir diferencias entre participaciones cercanas, por lo que sería preferible utilizar barras horizontales ordenadas por ventas.

## 6. Interpretación para gerencia

La Costa vende más por día-sucursal, con un promedio de USD 2,212.4, aunque la Sierra acumula más días registrados (168 frente a 112). La diferencia se debe a que la Sierra tiene tres sucursales y la Costa dos; por eso, una mayor cantidad de registros no significa necesariamente un mayor rendimiento diario. Gerencia puede considerar el promedio por día junto con las ventas acumuladas para evaluar las sucursales y orientar el seguimiento hacia las de menor volumen, especialmente Cuenca y Quito Sur.

---

**Fuente:** `data/ventas_diarias.csv` (280 registros, cinco sucursales, 56 días por sucursal; 28/09/2026–22/11/2026).  
**Herramientas:** Python con pandas/matplotlib y R con ggplot2.
