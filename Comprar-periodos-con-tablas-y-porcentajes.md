Pero si lo que queremos es ver el incremento del año 2015 sobre el 2013, entonces debemos crear medidas

La primera la creamos como

`Importe Año = [Importe]`

La segunda, menos 2 años, la creamos como

`Importe Año -2 = CALCULATE([Importe];PARALLELPERIOD(Calendario[Date];-2;YEAR))`

Aquí empleamos la función Calculate, sobre el Importe, y como filtro el mismo periodo de dos años antes.

Y para el incremento una sencilla división, usando la función DIVIDE por si hubiera ceros en el denominador.

`% Año/Año-2 = DIVIDE(‘Facturas ventas'[Importe Año];’Facturas ventas'[Importe Año -2])`

CONSEJO: el intelisense no entiende año, así que si quieres ayuda deberás escribir Facturas y buscar el campo.

Ahora podemos construir una tabla con

![](https://www.artesaniadelsoftware.com/wp-content/uploads/070416_1830_Compararper8.png)

Y nos faltara añadir un segmentador de años para poder indicar cuál es el origen. En nuestro caso como solo hay información de 3 años, no nos queda más remedio que tomar el 2015

![](https://www.artesaniadelsoftware.com/wp-content/uploads/070416_1830_Compararper9.png)

Obtenemos pues las ventas comparando 2015 con 2 años menos, 2013

![](https://www.artesaniadelsoftware.com/wp-content/uploads/070416_1830_Compararper10.png)


Y si compráramos con la hoja anterior los importes deberían coincidir

Por supuesto esto es sensible al contexto, así que si filtramos por familias o representantes se sigue aplicando.

En cambio no podemos filtrar por meses o trimestres, pues siempre está tomando 2 años menos: el intervalo completo del 2013.

Habrá pues que decidir un método y otro de cálculo según lo que nos interese representar.

Guardemos la hoja como ParallePeriod