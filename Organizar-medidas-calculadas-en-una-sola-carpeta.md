En Power BI, por defecto cualquier medida al crearse se coloca en la tabla en la que creamos. Puede que en muchos modelos de datos esto sea coherente pero también en muchas ocasiones conviene tenerlas todas agrupadas en un solo lugar.

Para hacerlo disponemos de un secillo truco que nos permitirá hacer esta agrupación. Tenemos que crear primero una tabla manual vacía que llamaremos por ejemplo “Cálculos”, lo hacemos mediante la opción “Especificar datos” y luego cada medida calculada le indicaremos que su “Tabla inicial” será esta.

1. Creamos la tabla manual “Cálculos”:

![](http://blog.blauservices.com/wp-content/uploads/2017/12/carpeta1.gif)

2. Medida a medida le indicamos que pertenece a la nueva tabla “Cálculos”

3. Eliminamos la “Columna1” que creó de forma predeterminada al crear la tabla.

![](http://blog.blauservices.com/wp-content/uploads/2017/12/carpeta2.gif)

Si guardamos el archivo, cerramos y volvemos a abrirlo veremos que ahora esta tabla ha cambiado de icono y se sitúa en primer lugar de manera que deisponemos los cálculos fácilmente al alcance.

![](http://blog.blauservices.com/wp-content/uploads/2017/12/calculos4.png)

Es necesario indicar que conviene realizar la creación de esta “carpeta” al inicio del proyecto y cuando creemos medidas calculadas que dependan de otras dispondremos de la referencia (tabla.Medida) adecuada, de otra forma deberíamos rehacer alguna fórmula para que se adecuase a la nueva referencia.