# TechCore: análisis de ventas

Proyecto Integrador M3. Convierte la facturación cruda de una cadena de computadores en un dataset limpio, un modelo relacional y un dashboard en Power BI.

## Resultados principales

| Indicador | Resultado |
|---|---|
| Ventas netas de descuento | $456.492 millones |
| Facturas | 30.000 |
| Productos vendidos | 90.012 unidades |
| Ticket promedio | $15,2 millones |

- Las ventas están estancadas: entre $40.200 y $43.100 millones por año de 2015 a 2024.
- Medellín y Bogotá concentran el 75% de las ventas.
- El ticket pasa de $7,6 a $22,8 millones según el cliente lleve uno o tres productos.
- Las facturas con descuento no llevan más unidades: 2,97 contra 3,02.
- El 49% de los clientes compró más de una vez y genera el 70% de las ventas.

Los montos se interpretan como pesos colombianos; el archivo original no indica la moneda.

## Contenido

| Carpeta | Descripción |
|---|---|
| `Avances/Avance_1` | Limpieza y transformación en Power Query |
| `Avances/Avance_2` | Modelo relacional en Python: 7 tablas y 6 relaciones |
| `Avances/Avance_3` | Dashboard en Power BI |
| `Documentacion` | README completo, conclusiones y recomendaciones |

## Modelo relacional

![Diagrama entidad-relación](Avances/Avance_2/diagrama_ER.png)

## Cómo reproducirlo

1. Abrir `Avance_1_Limpieza_Transformacion.pbix`, actualizar la ruta de `ventas.csv` en `RutaArchivo` y refrescar.
2. Exportar la tabla como `ventasTransformed.csv` en `Avances/Avance_1`.
3. Instalar las librerías: `pip install pandas numpy matplotlib openpyxl jinja2 ipykernel`.
4. Ejecutar completo `Avance_2_Modelo_Relacional.ipynb`, que genera `modeloVentas.xlsx`.
5. Abrir `Avance_3_Dashboard_PowerBI.pbix`, actualizar la ruta del Excel y refrescar.

Los `.pbix` se abren con Power BI Desktop. GitHub no los muestra en el navegador.
