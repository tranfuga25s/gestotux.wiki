# Peluquería canina

La idea detrás de este sistema es agregar un plugin que sea capaz de gestionar los datos necesarios para que los clientes puedan llevar el registro de en que momentos se realiza un trabajo en la peluquería canina y gestionar su facturación y cobro.

## Detalle

El plugin deberá poder llevar control de los siguientes elementos:
* Perros
* Dueños
* Cortes o atenciones.

### Perros
Un perro estará asociado con un solo dueño. 
Cada perro tendrá registrado:
* Fecha de ingreso
* Ultima visita
* Dueño.
* Nombre/alias.
* Preferencia de corte o horarios.
* Notas privadas.

### Dueños
Cada dueño será registrado como un cliente. Cada dueño puede tener múltiples mascotas asociadas.
Datos extras para el dueño:
* Fecha de alta ( puede ser distinta a la de alta de cliente )
*

### Corte o atención
Cada perro tendrá muchas atenciones las cuales quedarán registradas en el sistema.
Para cada atención se tendrán los siguientes parametros:
* Identificador del perro/mascota
* Identificador del dueño.
* Fecha de atención ( futura o pasada )
* Preferencias de corte asignadas.
* Horario de retiro d la mascota.
* Horario de ingreso de la mascota.
* Cancelado
* Notas privadas.
* Entrada en cuenta corriente.
* Precio cobrado.
* Servicios prestados (varios).

### Tipos de atención
Cada atención podrá tener varios servicios prestables a realizar.
* Identificador único
* Nombre
* Descripción
* Precio sugerido.

