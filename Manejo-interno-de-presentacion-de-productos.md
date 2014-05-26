¿Como se organiza internamente los datos para mostrar los prodcutos junto con datos agregados manualmente en las listas de productos, descuentos y entradas manuales en compras, presupuestos y ventas?

## Estructura

ECBProductosModel ----->  ECBProductosFilter -----> CBProductos
      |                                                  |
      |                           +----------------------+
      |                           |  
      +-------------------> MProductosTotales ----> TVLista

### ECBProductosModel
### ECBProductosFilter
### MProductosTotales