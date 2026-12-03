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

### H1 ·Electrónica vende más, pero pierde dinero por sus descuentos
Es el 34% de las ventas netas, pero su margen es de −$4.167 (−2,8%). Su descuento promedio (18,3%) duplica al de las demás categorías. La pérdida se concentra en algunos productos: seis de ellos sí ganan (+$4.596).

### H2 ·Las devoluciones le quitan cerca de 13 puntos de margen a Ropa y Calzado, pero no son las que menos aportan
Reembolsan el 19,5% y el 18,0% de lo que venden, tres veces más que el resto. Sin devoluciones tendrían un margen cercano al 42%; con ellas, caen al 28–30%. Aun así, Calzado es la categoría que más margen aporta (29,7% del total). **H2 se confirma parcialmente: ** las devoluciones reducen el margen, pero no explican cuáles son las categorías menos rentables. 

### H3 · Vender más no garantiza ganar más: 
la categoría que más vende es la única que pierde dinero Electrónica es 1.ª en ventas (34% del total) y última en margen (−$4.167). En las otras siete categorías, el orden de ventas y de margen casi coincide. **H3 se confirma, explicada por un solo caso: ** Electrónica, por sus descuentos.

## 5. Recomendación
 
Recomiendo **revisar los descuentos de los productos de Electrónica que pierden dinero y analizar las devoluciones de los productos de Ropa y Calzado con reembolso mayor al 20%** porque **Electrónica genera el 34% de las ventas con margen negativo y las devoluciones le quitan cerca de 13 puntos de margen a Ropa y Calzado**, y lo mediría con **el margen de contribución por categoría y la tasa de reembolso por producto, comparando el cuarto trimestre (Q4: octubre a diciembre de 2026) contra el tercer trimestre (Q3: julio a septiembre de 2026), que es el periodo analizado**.

 
## 6. Límites
- **Devoluciones:** se asumió que el producto devuelto no se revende. Si vuelve al inventario, la pérdida de Ropa y Calzado es menor.
- **Costos que faltan: ** no se incluyen el costo logístico de las devoluciones, las comisiones de pago ni el marketing, así que el margen real es más bajo.
- **Sin causa de las devoluciones: ** los datos no dicen por qué se devuelven los productos (talla, calidad o entrega tardía).
- **Un solo trimestre:** no se puede saber si el patrón es por temporada o permanente.
