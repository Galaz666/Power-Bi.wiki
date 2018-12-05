Hemos visto con las funciones de inteligencia de tiempo que podemos comparar un año con su anterior. Pero qué pasa si los periodos de comparación no son un año menos, pues debemos usar la función DAX PARALLELPERIOD. Y además todo dependerá de cómo queramos mostrar los datos.

Comparar periodos con matriz o visualmente

Empecemos con un ejemplo sencillo, mostrar las ventas por representante del 2015 y 2013.

Añadimos una Matriz, en Valores el Importe, en Filas el Representante, y en Columnas el Año

![](https://www.artesaniadelsoftware.com/wp-content/uploads/070416_1830_Compararper1.png)

Y obtenemos la información de 3 años

![](https://www.artesaniadelsoftware.com/wp-content/uploads/070416_1830_Compararper2.png)

Añadimos un segmentador por años y seleccionamos los dos años a comprar, 2013 y 2015. Obtenemos solo su información.

![](https://www.artesaniadelsoftware.com/wp-content/uploads/070416_1830_Compararper3.png)

Para ver la información más visualmente vamos a añadir un Gráfico de columnas agrupadas, con

![](https://www.artesaniadelsoftware.com/wp-content/uploads/070416_1830_Compararper4.png)

Como vemos se muestra la información de esos dos años

![](https://www.artesaniadelsoftware.com/wp-content/uploads/070416_1830_Compararper5.png)

Y si ponemos un gráfico de columnas agrupadas por meses con el Importe acumulado (TOTALYTD)

![](https://www.artesaniadelsoftware.com/wp-content/uploads/070416_1830_Compararper6.png)

Tenemos también las ventas acumuladas mes a mes de los dos años.

![](https://www.artesaniadelsoftware.com/wp-content/uploads/070416_1830_Compararper7.png)




