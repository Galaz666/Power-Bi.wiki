Título dinámico en Power BI
PÚBLICADO EN 13 FEBRERO, 2017 POR ROGER TORNÉ
Aunque Power BI dispone de la caja de texto, herramienta que escogeríamos para poner un título en un informe, también lo podemos hacer con una ficha (Card) y como a la ficha se le puede asociar un valor y este valor puede ser una fórmula DAX, rápidamente caemos en que es posible disponer de un texto que responda por ejemplo a la selección de un filtro.

En el caso de ejemplo, basado en los datos de población por edad que facilita el INE hemos añadido una nueva medida llamada “Título” y la hemos compuesto con la siguiente expresión:

`Titulo = IF(HASONEVALUE('INE POBLACION'[Provincia]); "Población por edad en " & VALUES('INE POBLACION'[Provincia]); "Población por edad a nivel nacional")`

La fórmula se lee de la siguiente manera: si hay una provincia seleccionada, el título se compondrá de la concatenación del texto “Población por edad en ” con el valor del campo que contiene las provincias (‘INE POBLACION'[Provincia]), y en caso de no tener ninguna provincia seleccionada el título será fijo con el valor “Población por edad a nivel nacional”.

Siguiendo el mismo patrón se ha realizado un subtítulo de la misma forma, aunque en esta ocasión con la selección del sexo.

![](http://blog.blauservices.com/wp-content/uploads/2017/02/gg14.png)

https://youtu.be/wZ-y12MfsIw