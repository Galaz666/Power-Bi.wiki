En muchos informes que se deben actualizar con frecuencia muchos usuarios se sienten algo perdidos al analizar la información si no conocen la última fecha de actualización del conjunto de datos. Es posible que analicemos un conjunto que se actualiza varias veces al día y es lógico que este dato tenga su importancia.

La solución es simple, solo tenemos que crear una tabla que se rellene cada vez que reciba la orden de actualización, para ello, debemos ir a “Obtener datos”, “Consulta en blanco”, luego entramos en el “Editor avanzado”.

![](http://blog.blauservices.com/wp-content/uploads/2017/11/ta4.png)

y podemos copiar y pegar el siguiente código:

<pre class="prettyprint">let
    FechaHoraDeHoy = DateTime.From(DateTimeZone.SwitchZone(DateTimeZone.FixedLocalNow(),1)),
    ConvierteATabla = #table(1, {{FechaHoraDeHoy}}),
    RenombreColumna = Table.RenameColumns(ConvierteATabla,{{"Column1", "Última actualización"}}),
    TipoFechaHora = Table.TransformColumnTypes(RenombreColumna,{{"Última actualización", type datetime}}),
in
    TipoFechaHora</pre>

Luego, en cualquier informe podemos incluir, por ejemplo, un visual tipo “Tarjeta” tal como muestra la siguiente imagen.

![](http://blog.blauservices.com/wp-content/uploads/2017/11/actualizar2.png)