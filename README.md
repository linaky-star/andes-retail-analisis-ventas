# Andes Retail Group: ¿por qué cayeron las ventas en 2025?

**Proyecto individual · Power BI**

![Dashboard](overview.png)

## Contexto y problema

Andes Retail Group es una cadena minorista (caso de estudio con datos de práctica) que vende deportes, electrónica, hogar y ropa en Chile, Colombia y Perú. Entre 2024 y 2025 sus ingresos bajaron, y la pregunta era si el problema estaba en los precios, en el margen o en los clientes.

## Lo que hice

- Preparé y transformé los datos de ventas de 2024 y 2025 (5.000 pedidos) y creé una jerarquía de fechas para comparar por año, trimestre y mes.
- Construí un dashboard de dos páginas:
  - **Resumen:** ingresos, unidades y costo, con su evolución mensual y filtros por región, país, categoría y año.
  - **Detalle:** comparación 2024 vs. 2025 por país, categoría, segmento de cliente y estación.
- Armé una tabla de diagnóstico que pone lado a lado pedidos, clientes, ingresos, unidades, precio promedio y margen, para encontrar la causa de la caída.

## Hallazgo

| Indicador | 2024 | 2025 | Variación |
|---|---:|---:|---:|
| Ingresos | 2.863.384 | 2.668.610 | −6,8 % |
| Clientes | 2.234 | 2.117 | −5,2 % |
| Pedidos | 2.550 | 2.450 | −3,9 % |
| Precio unitario promedio | 96,68 | 96,07 | −0,6 % |
| Margen | 35,13 % | 35,07 % | estable |

Los ingresos cayeron un 6,8 %, pero **no por precios ni por rentabilidad**: el precio promedio y el margen (≈35 %) se mantuvieron estables. La causa principal fue la **pérdida de clientes (−5,2 %)**, concentrada sobre todo en el segmento **Premium** y en la temporada de verano.

![Detalle](detalle.png)

## Recomendación

Enfocar los esfuerzos en recuperar y retener a los clientes Premium (por ejemplo, con campañas de fidelización antes de la temporada alta), en lugar de bajar precios, porque el problema no es el precio.

## Herramientas y habilidades

Power BI · Power Query · modelado de fechas · visualización comparativa · diagnóstico de causas

## Archivos

- `Trabajo_final_agosto26 (1).pbix`: archivo de Power BI (se abre con Power BI Desktop, gratuito).
- `overview.png` y `detalle.png`: capturas del dashboard.
