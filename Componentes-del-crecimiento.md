Tradicionalmente, cuando realizamos un análisis del crecimiento, comparamos los datos actuales con los del año anterior o cualquier otro periodo en valores absolutos o porcentuales. La mayor parte de empresas no van a buscar mayor detalle y se conforman con esta métrica aplicada a las dimensiones de producto, división, geográfica, etc.

El análisis de componentes del crecimiento añade un poco más de sofisticación descomponiendo el crecimiento en varios factores para conocer como el volumen de ventas (unidades vendidas) ha afectado al crecimiento o el efecto que ha tenido la variación del precio o el impacto de los nuevos lanzamientos o el de los productos descartado, también se incluye un efecto genérico, habitualmente un remanente debido a que en ocasiones pueden aumentar o disminuir la proporción de venta de productos caros puesto que incluso manteniendo el volumen invariable y el mismo precio podríamos tener este efecto.

Aunque la composición del crecimiento puede realizarse con diferentes variables, en este artículo lo hemos hecho con 5: Efecto precio, Efecto volumen, Impacto genérico, Productos nuevos y Productos discontinuados.

![](http://blog.blauservices.com/wp-content/uploads/2017/05/ec1.png)

El resultado es un gráfico como el de arriba. La lectura de este caso es que la empresa ha perdido algo más de 11 millones de un periodo a otro a pesar de que ha vendido más volumen (que le han reportado casi 4,5 millones), además ha impulsado algo las ventas con productos nuevos pero la caida de ventas no se ha podido evitar debido a la rebaja de precios. En este caso el efecto genérico y el de productos discontinuados no ha tenido un gran impacto.

En las fórmulas hemos utilizado los sufijos Ant para referirnos al periodo previo y Act para el periodo actual. Las fórmulas genéricas serian:

– Efecto precio = Unidades Ant * (Precio Act – Precio Ant)
– Efecto volumen = Precio Ant * (Unidades Act – Unidades Ant)
– Efecto genérico = (Unidades Act – Unidades Ant) * (Precio Act– Precio Ant)
– Efecto nuevos productos = Ventas actuales de elementos que no estaban en el periodo previo.
– Efecto productos discontinuados = Ventas de elementos que estaban en el periodo previo y que en el periodo actual no están.

Es importe remarcar que para el cálculo de las tres primeras debemos descartar aquellas ventas de productos que o bien no tienen venta anterior o bien no disponen de venta actual, puesto que estas ventas son utilizadas en el cálculo de los dos componentes posteriores.
Para poder seguir el ejemplo hemos dispuesto dos tablas, en una se incluyen las ventas y en la otra una jerarquia de productos. Además construiremos una tabla de fechas como apoyo a la tabla de ventas y una tabla manual. La tabla de ventas dispone de datos de los años 2013 y 2014 por lo que en el ejemplo solo podremos ver el crecimiento de 2014 respecto de 2013.

Disponéis de [archivo de Excel](http://blog.blauservices.com/?attachment_id=1496) con los datos de origen así como un [ archivo de Power BI ](http://blog.blauservices.com/?attachment_id=1497) (en un zip) para abrirlo con el Desktop. Al abrir el pbix deberéis cambiar el origen de datos por la carpeta donde tengáis el archivo Excel.

Con la opción de introducir datos creamos una nueva tabla introduciendo a mano los datos como la siguiente imagen.

![](http://blog.blauservices.com/wp-content/uploads/2017/05/ec3.png)

Creamos una tabla para las fechas

`Fechas = CALENDAR (MINX (Ventas; [Fecha]); MAXX (Ventas; [Fecha]))`

Añadimos la columna “Año”
`Año = YEAR(Fechas[Fecha])`

Relacionamos las tablas

![](http://blog.blauservices.com/wp-content/uploads/2017/05/ec4.png)

Creamos las medidas necesarias:

<pre class="prettyprint prettyprinted" style=""><span class="typ">Valores</span><span class="pln"> </span><span class="typ">Act</span><span class="pln"> </span><span class="pun">=</span><span class="pln"> SUM</span><span class="pun">(</span><span class="typ">Ventas</span><span class="pun">[</span><span class="typ">Importe</span><span class="pun">])</span><span class="pln">

</span><span class="typ">Valores</span><span class="pln"> </span><span class="typ">Ant</span><span class="pln"> </span><span class="pun">=</span><span class="pln"> CALCULATE</span><span class="pun">(</span><span class="typ">Ventas</span><span class="pun">[</span><span class="typ">Valores</span><span class="pln"> </span><span class="typ">Act</span><span class="pun">];</span><span class="pln">SAMEPERIODLASTYEAR</span><span class="pun">(</span><span class="typ">Fechas</span><span class="pun">[</span><span class="typ">Fecha</span><span class="pun">]))</span><span class="pln">

</span><span class="typ">Crecimiento</span><span class="pln"> </span><span class="pun">=</span><span class="pln"> </span><span class="typ">Ventas</span><span class="pun">[</span><span class="typ">Valores</span><span class="pln"> </span><span class="typ">Act</span><span class="pun">]</span><span class="pln"> </span><span class="pun">–</span><span class="pln"> </span><span class="typ">Ventas</span><span class="pun">[</span><span class="typ">Valores</span><span class="pln"> </span><span class="typ">Ant</span><span class="pun">]</span><span class="pln">

</span><span class="typ">Unidades</span><span class="pln"> </span><span class="typ">Act</span><span class="pln"> </span><span class="pun">=</span><span class="pln"> SUM</span><span class="pun">(</span><span class="typ">Ventas</span><span class="pun">[</span><span class="typ">Unidades</span><span class="pun">])</span><span class="pln">

</span><span class="typ">Unidades</span><span class="pln"> </span><span class="typ">Ant</span><span class="pln"> </span><span class="pun">=</span><span class="pln"> CALCULATE</span><span class="pun">(</span><span class="typ">Ventas</span><span class="pun">[</span><span class="typ">Unidades</span><span class="pln"> </span><span class="typ">Act</span><span class="pun">];</span><span class="pln"> SAMEPERIODLASTYEAR</span><span class="pun">(</span><span class="typ">Fechas</span><span class="pln"> </span><span class="pun">[</span><span class="typ">Fecha</span><span class="pun">]))</span><span class="pln">

</span><span class="typ">Precio</span><span class="pln"> </span><span class="typ">Act</span><span class="pln"> </span><span class="pun">=</span><span class="pln"> DIVIDE</span><span class="pun">(</span><span class="typ">Ventas</span><span class="pun">[</span><span class="typ">Valores</span><span class="pln"> </span><span class="typ">Act</span><span class="pun">];</span><span class="pln"> </span><span class="typ">Ventas</span><span class="pun">[</span><span class="typ">Unidades</span><span class="pln"> </span><span class="typ">Ant</span><span class="pun">])</span><span class="pln">

</span><span class="typ">Precio</span><span class="pln"> </span><span class="typ">Ant</span><span class="pln"> </span><span class="pun">=</span><span class="pln"> CALCULATE</span><span class="pun">(</span><span class="typ">Ventas</span><span class="pun">[</span><span class="typ">Precio</span><span class="pln"> </span><span class="typ">Act</span><span class="pun">];</span><span class="pln"> SAMEPERIODLASTYEAR</span><span class="pun">(</span><span class="typ">Fechas</span><span class="pun">[</span><span class="typ">Fecha</span><span class="pun">]))</span></pre>

Finalmente componemos el cálculo final:

<pre class="prettyprint prettyprinted" style=""><span class="typ">Componentes</span><span class="pln"> de crecimiento </span><span class="pun">=</span><span class="pln"> 

VAR </span><span class="typ">ImpactDelPrecio</span><span class="pln"> </span><span class="pun">=</span><span class="pln">
SUMX</span><span class="pun">(</span><span class="pln">
ADDCOLUMNS</span><span class="pun">(</span><span class="pln">
VALUES</span><span class="pun">(</span><span class="typ">Productos</span><span class="pun">[</span><span class="typ">Producto</span><span class="pun">]);</span><span class="pln">
</span><span class="str">"Precio"</span><span class="pun">;</span><span class="pln"> </span><span class="pun">[</span><span class="typ">Unidades</span><span class="pln"> </span><span class="typ">Ant</span><span class="pun">]</span><span class="pln">
</span><span class="pun">*</span><span class="pln"> </span><span class="pun">(</span><span class="pln">
IF</span><span class="pun">(</span><span class="pln">
ISBLANK</span><span class="pun">([</span><span class="typ">Precio</span><span class="pln"> </span><span class="typ">Act</span><span class="pun">])</span><span class="pln"> </span><span class="pun">||</span><span class="pln"> ISBLANK</span><span class="pun">([</span><span class="typ">Precio</span><span class="pln"> </span><span class="typ">Ant</span><span class="pun">])</span><span class="pln"> </span><span class="pun">||</span><span class="pln"> </span><span class="pun">[</span><span class="typ">Precio</span><span class="pln"> </span><span class="typ">Act</span><span class="pun">]=</span><span class="lit">0</span><span class="pln"> </span><span class="pun">||</span><span class="pln"> </span><span class="pun">[</span><span class="typ">Precio</span><span class="pln"> </span><span class="typ">Ant</span><span class="pun">]=</span><span class="lit">0</span><span class="pun">;</span><span class="pln">
</span><span class="lit">0</span><span class="pun">;</span><span class="pln">
</span><span class="pun">[</span><span class="typ">Precio</span><span class="pln"> </span><span class="typ">Act</span><span class="pun">]</span><span class="pln"> </span><span class="pun">-</span><span class="pln"> </span><span class="pun">[</span><span class="typ">Precio</span><span class="pln"> </span><span class="typ">Ant</span><span class="pun">]</span><span class="pln">
</span><span class="pun">)</span><span class="pln">
</span><span class="pun">)</span><span class="pln">
</span><span class="pun">);</span><span class="pln">
</span><span class="pun">[</span><span class="typ">Precio</span><span class="pun">]</span><span class="pln">
</span><span class="pun">)</span><span class="pln">


VAR </span><span class="typ">ImpactoDelVolumen</span><span class="pln"> </span><span class="pun">=</span><span class="pln">
SUMX</span><span class="pun">(</span><span class="pln">
ADDCOLUMNS</span><span class="pun">(</span><span class="pln">
VALUES</span><span class="pun">(</span><span class="typ">Productos</span><span class="pun">[</span><span class="typ">Producto</span><span class="pun">]);</span><span class="pln">
</span><span class="str">"Volumen"</span><span class="pun">;</span><span class="pln"> </span><span class="pun">(</span><span class="pln">
IF</span><span class="pun">(</span><span class="pln">
ISBLANK</span><span class="pun">([</span><span class="typ">Precio</span><span class="pln"> </span><span class="typ">Act</span><span class="pun">])</span><span class="pln"> </span><span class="pun">||</span><span class="pln"> ISBLANK</span><span class="pun">([</span><span class="typ">Precio</span><span class="pln"> </span><span class="typ">Ant</span><span class="pun">])</span><span class="pln"> </span><span class="pun">||</span><span class="pln"> </span><span class="pun">[</span><span class="typ">Precio</span><span class="pln"> </span><span class="typ">Act</span><span class="pun">]=</span><span class="lit">0</span><span class="pln"> </span><span class="pun">||</span><span class="pln"> </span><span class="pun">[</span><span class="typ">Precio</span><span class="pln"> </span><span class="typ">Ant</span><span class="pun">]=</span><span class="lit">0</span><span class="pun">;</span><span class="pln">
</span><span class="lit">0</span><span class="pun">;</span><span class="pln">
</span><span class="pun">[</span><span class="typ">Unidades</span><span class="pln"> </span><span class="typ">Act</span><span class="pun">]</span><span class="pln"> </span><span class="pun">-</span><span class="pln"> </span><span class="pun">[</span><span class="typ">Unidades</span><span class="pln"> </span><span class="typ">Ant</span><span class="pun">]</span><span class="pln">
</span><span class="pun">)</span><span class="pln">
</span><span class="pun">)</span><span class="pln">
</span><span class="pun">*</span><span class="pln"> </span><span class="pun">[</span><span class="typ">Precio</span><span class="pln"> </span><span class="typ">Ant</span><span class="pun">]</span><span class="pln">
</span><span class="pun">);</span><span class="pln">
</span><span class="pun">[</span><span class="typ">Volumen</span><span class="pun">]</span><span class="pln">
</span><span class="pun">)</span><span class="pln">


VAR </span><span class="typ">ImpactoGenerico</span><span class="pln"> </span><span class="pun">=</span><span class="pln">
SUMX</span><span class="pun">(</span><span class="pln">
ADDCOLUMNS</span><span class="pun">(</span><span class="pln">
VALUES</span><span class="pun">(</span><span class="typ">Productos</span><span class="pun">[</span><span class="typ">Producto</span><span class="pun">]);</span><span class="pln">
</span><span class="str">"Generico"</span><span class="pun">;</span><span class="pln"> IF</span><span class="pun">(</span><span class="pln">
ISBLANK</span><span class="pun">([</span><span class="typ">Precio</span><span class="pln"> </span><span class="typ">Act</span><span class="pun">])</span><span class="pln"> </span><span class="pun">||</span><span class="pln"> ISBLANK</span><span class="pun">([</span><span class="typ">Precio</span><span class="pln"> </span><span class="typ">Ant</span><span class="pun">])</span><span class="pln"> </span><span class="pun">||</span><span class="pln"> </span><span class="pun">[</span><span class="typ">Precio</span><span class="pln"> </span><span class="typ">Act</span><span class="pun">]=</span><span class="lit">0</span><span class="pln"> </span><span class="pun">||</span><span class="pln"> </span><span class="pun">[</span><span class="typ">Precio</span><span class="pln"> </span><span class="typ">Ant</span><span class="pun">]=</span><span class="lit">0</span><span class="pun">;</span><span class="pln">
</span><span class="lit">0</span><span class="pun">;</span><span class="pln">
</span><span class="pun">([</span><span class="typ">Precio</span><span class="pln"> </span><span class="typ">Act</span><span class="pun">]</span><span class="pln"> </span><span class="pun">-</span><span class="pln"> </span><span class="pun">[</span><span class="typ">Precio</span><span class="pln"> </span><span class="typ">Ant</span><span class="pun">])</span><span class="pln">
</span><span class="pun">)</span><span class="pln">
</span><span class="pun">*</span><span class="pln"> </span><span class="pun">([</span><span class="typ">Unidades</span><span class="pln"> </span><span class="typ">Act</span><span class="pun">]</span><span class="pln"> </span><span class="pun">-</span><span class="pln"> </span><span class="pun">[</span><span class="typ">Unidades</span><span class="pln"> </span><span class="typ">Ant</span><span class="pun">])</span><span class="pln">
</span><span class="pun">);</span><span class="pln">
</span><span class="pun">[</span><span class="typ">Generico</span><span class="pun">]</span><span class="pln">
</span><span class="pun">)</span><span class="pln">


VAR </span><span class="typ">ImpactoNuevosProductos</span><span class="pln"> </span><span class="pun">=</span><span class="pln">
SUMX</span><span class="pun">(</span><span class="pln">
ADDCOLUMNS</span><span class="pun">(</span><span class="pln">
VALUES</span><span class="pun">(</span><span class="typ">Productos</span><span class="pun">[</span><span class="typ">Producto</span><span class="pun">]);</span><span class="pln">
</span><span class="str">"Nuevos"</span><span class="pun">;</span><span class="pln"> IF</span><span class="pun">(</span><span class="pln">ISBLANK</span><span class="pun">([</span><span class="typ">Valores</span><span class="pln"> </span><span class="typ">Ant</span><span class="pun">])</span><span class="pln"> </span><span class="pun">||</span><span class="pln"> </span><span class="pun">[</span><span class="typ">Valores</span><span class="pln"> </span><span class="typ">Ant</span><span class="pun">]</span><span class="pln"> </span><span class="pun">=</span><span class="pln"> </span><span class="lit">0</span><span class="pun">;</span><span class="pln"> </span><span class="pun">[</span><span class="typ">Valores</span><span class="pln"> </span><span class="typ">Act</span><span class="pun">];</span><span class="pln"> </span><span class="lit">0</span><span class="pun">)</span><span class="pln">
</span><span class="pun">);</span><span class="pln">
</span><span class="pun">[</span><span class="typ">Nuevos</span><span class="pun">]</span><span class="pln">
</span><span class="pun">)</span><span class="pln">


VAR </span><span class="typ">ImpactoDiscontProductosPrev</span><span class="pln"> </span><span class="pun">=</span><span class="pln">
SUMX</span><span class="pun">(</span><span class="pln">
ADDCOLUMNS</span><span class="pun">(</span><span class="pln">
VALUES</span><span class="pun">(</span><span class="typ">Productos</span><span class="pun">[</span><span class="typ">Producto</span><span class="pun">]);</span><span class="pln">
</span><span class="str">"Discont"</span><span class="pun">;</span><span class="pln"> IF</span><span class="pun">(</span><span class="pln">ISBLANK</span><span class="pun">([</span><span class="typ">Valores</span><span class="pln"> </span><span class="typ">Act</span><span class="pun">])</span><span class="pln"> </span><span class="pun">||</span><span class="pln"> </span><span class="pun">[</span><span class="typ">Valores</span><span class="pln"> </span><span class="typ">Act</span><span class="pun">]</span><span class="pln"> </span><span class="pun">=</span><span class="pln"> </span><span class="lit">0</span><span class="pun">;</span><span class="pln"> </span><span class="pun">[</span><span class="typ">Valores</span><span class="pln"> </span><span class="typ">Ant</span><span class="pun">];</span><span class="pln"> </span><span class="lit">0</span><span class="pun">)</span><span class="pln">
</span><span class="pun">);</span><span class="pln">
</span><span class="pun">[</span><span class="typ">Discont</span><span class="pun">]</span><span class="pln">
</span><span class="pun">)</span><span class="pln">
VAR </span><span class="typ">ImpactoDiscontProductos</span><span class="pln"> </span><span class="pun">=</span><span class="pln"> </span><span class="pun">-</span><span class="pln"> </span><span class="typ">ImpactoDiscontProductosPrev</span><span class="pln">


RETURN
SWITCH</span><span class="pun">(</span><span class="pln">
MAX</span><span class="pun">(</span><span class="str">'Efectos Crecimiento'</span><span class="pun">[</span><span class="typ">Orden</span><span class="pun">]);</span><span class="pln">
</span><span class="lit">1</span><span class="pun">;</span><span class="pln"> </span><span class="typ">ImpactDelPrecio</span><span class="pun">;</span><span class="pln">
</span><span class="lit">2</span><span class="pun">;</span><span class="pln"> </span><span class="typ">ImpactoDelVolumen</span><span class="pun">;</span><span class="pln">
</span><span class="lit">3</span><span class="pun">;</span><span class="pln"> </span><span class="typ">ImpactoGenerico</span><span class="pun">;</span><span class="pln">
</span><span class="lit">4</span><span class="pun">;</span><span class="pln"> </span><span class="typ">ImpactoNuevosProductos</span><span class="pun">;</span><span class="pln">
</span><span class="lit">5</span><span class="pun">;</span><span class="pln"> </span><span class="typ">ImpactoDiscontProductos</span><span class="pun">;</span><span class="pln">
BLANK</span><span class="pun">()</span><span class="pln">
</span><span class="pun">)</span></pre>

Mediante un gráfico del tipo “Waterfall” podemos graficar el resultado

![](http://blog.blauservices.com/wp-content/uploads/2017/05/ec5.png)

También podemos añadir una matriz con el detalle de los productos, familias o el nivel detetalle deseado

http://blog.blauservices.com/?p=1495


