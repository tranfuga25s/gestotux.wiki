# Sucursales

Este plugin permite la administración de diferentes tipos de sucursales dentro de el sistema de un mismo cliente.
Casa sucursal va a contener los siguientes datos:
* **Identificador**: Identificador del número de sucursal
* **Nombre**: Nombre de la sucursal
* **Dirección**: Dirección completa de la ubicación de la sucursal.
* **Ciudad**: Ciudad donde está ubicada la sucursal.
* **Pais**: Pais donde está ubicada la sucursal.
* **Encargado**: Encargado de la sucursal.
* **Telefono Fijo**
* **Telefono Celular**
* **Email** Dirección de email de la sucursal.

Cuando se agrega una nueva sucursal los siguientes datos van a estar relacionados y sectorizados por sucursal:
## Cajas
Una caja solo está disponible en una sucursal. Solo se listarán las diferentes cajas que estén disponible por sucursal cuando se desea realizar una operación de compra, venta, etc a través de un comprobante cuando la forma de pago es en contado.
## Stock de productos
La cantidad de stock de un producto cualquiera del sistema será dependiente de la sucursal. Por lo tanto, se tendrá un listado de stock por cada sucursal que exista en el sistema.
Para transferir stock entre sucursales, Se agregará una nueva interfaz que permite elegir la cantidad de productos que se transfieren entre sucursales, lo cual generará un remito interno de envío entre sucursales y actualizará el stock de el producto transferido entre sucursales.
Se agregará un reporte que permita visualizar el stock por sucursal y el listado de productos sin stock en cada sucursal para controlar la cantidad de elementos faltantes.
En cada venta realizada se descontará el stock de la sucursal en donde se esté realizando la venta.
## Cobro de servicios
Cada servicio declarado en el sistema podrá tener especificado la sucursal sobre la cual se aplica, o sobre cualquiera de ellas. Cuando se realice el pago de los comprobantes emitidos para el servicio, se registrará en que sucursal fue cobrado.
## Emisión de garantías
Cuando se emita una nueva garantía se registrará en que sucursal fue realizada la emisión y cuál empleado fue el responsable de emitir la garantía junto con la compra.
## Emisión de cualquier comprobante (se deja registro).
Cuando se realice la emisión de cualquier comprobante de el sistema, se dejará un registro de la operación relacionando cada comprobante con el empleado que estuvo a cargo de la emisión del mismo.
## Gastos
Se podrá categorizar los gastos según la sucursal en la cual se dió  de alta el mismo.

# Modificaciones de Usuarios
El sistema tendrá disponible la posibilidad de ingresar diferentes usuarios en el sistema.

En el caso de que se esté utilizando una base de datos integrada (SQLite), el usuario podrá seleccionarse al iniciar el sistema, con posibilidad de dejar asociado directamente una persona en x computadora automáticamente para evitar la selección de usuario al iniciar el programa.

En el caso de que se esté utilizando una base de datos distribuida (MySQL), el usuario corresponderá con el usuario MySQL correspondiente en el servidor. Se deberá de usar este usuario para inicar sesión con la base de datos y poder utilizar el programa.

Cada usuario podrá elegir como predeterminada cual es la sucursal a la cual está asociado para evitar seleccionar la sucursal al iniciar el programa.


