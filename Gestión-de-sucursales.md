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
Para transferir stock entre sucursales, 
## Cobro de servicios
## Emisión de garantías
## Emisión de cualquier comprobante (se deja registro).
## Gastos

Cada sucursal puede tener diferentes empleados asociados o usuarios autorizados (relacionados con usuarios MySQL).