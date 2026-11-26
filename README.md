# mercadonorte-delivery-analysis
analisis de datos
# Mercado Norte · Presenta una desconexión entre el crecimiento de sus ventas y la generación de rentabilidad.
 
**Rol:** Data Analyst Junior en mercado norte. Le reporto a ecommerce director.
**Datos:** sintéticos, creados para un caso de estudio.
 
## 1. El problema
- **Situación:** Las ventas suben, pero esto no se ve reflejado en el margen, se reportan altas devoluciones en algunas categorías y entregas tarde en la costa
y casi todos los clientes compran una sola vez.
- **Complicación: ** la rentabilidad a pesar del incremento de las ventas.
- **Pregunta:** ¿Qué categorías de productos generan mayor y menor margen de contribución durante el tercer trimestre de 2026, en relación con sus ventas netas, y cómo están influyendo los descuentos y las devoluciones en su rentabilidad?.
 
## 2. Hipótesis
| # | Hipótesis | Consulta que la prueba |
|---|---|---|
| H1 |Las categorías con mayores descuentos tienen menor margen de contribución, aunque vendan más| sql/01_tamano.sql |
| H2 | Las categorías con más devoluciones aportan menos económicamente por la pérdida de ingresos y los costos asociados| sql/02_donde.sql |
| H3 |Un mayor volumen de ventas no implica un mayor margen de contribución | sql/03_cuanto_vale.sql |  
 
## 3. Los datos
| # | Archivo | Filas |
|---|---|---|
| 1 |customers.csv| un cliente| 
| 2 |products.csv| un producto|
| 3 |orders.csv| un pedido|
| 4 |order_items.csv| una línea de un pedido|
| 4 |returns.csv| una línea devuelta|
| 5 |reviews.csv| la calificación de un pedido|
| 6 |marketing_spend.csv| gasto de un canal en un mes|


 
## 4. Hallazgos
### [Título-conclusión del resultado 1]
### [Título-conclusión del resultado 2]
### [Título-conclusión del resultado 3]
 
## 5. Recomendación
Recomiendo ___ porque ___, y lo mediría con ___.
 
## 6. Límites
Qué dato falta y qué no puedo afirmar con estos datos.
