En este documento se describe como se implementa la relación entre productos y unidades de medidas.

## Unidades de Medida
Ejemplos:
* Kilo, gramos, tonelada
* Unidad, Caja de X unidades...
* Paquete individual, caja de 15, etc...
* Otro definidos por el usuario

### Relaciones internas
Cada unidad tiene una relación con las del mismo tipo de manera horizontal. Esta relación va a estar determinada como tener el mismo padre dentro del árbol de unidades.

Cada unidad puede ser convertida en otras unidades dentro de la misma rama del árbol mediante un factor de conversión respecto al padre.

*Tabla:* unidades_productos
### Campos definidos.
* _id_unidad_: Identificador de la unidad.
* _nombre_: Nombre largo de la unidad
* _descripcion_: Descripción de la unidad para mejor entendimiento.
* _factor_: Factor de conversión respecto al padre. Si es un padre deberá ser 1.00.
* _abreviacion_: Texto abreviado que se mostrará al usuario.
* _id_padre_: Identificador del padre.

## Relación con productos
Cada producto podrá tener una o varias relaciones con las unidades, por lo tanto, podrá venderse en varias formas de unidad. Cada producto podrá definir cuales unidades son las que tendrá asociadas.

Para esta relación se utilizará la tabla *productos_unidades* que contendrá los siguientes campos:
* _id_producto_: Identificador del producto.
* _id_unidadad_: Identificador de la unidad.
