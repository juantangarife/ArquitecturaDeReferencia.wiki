En esta zona tenemos los servicios de negocio que soportan directamente las funcionalidades para las líneas de negocio de CCP, como lo son la distribución de productos y la entrega de insights de negocio.

Esto se ve reflejado en las subzonas de comercialización de productos, relacionamiento con clientes e insights de negocio

## SZ-2.1 Subzona de Comercialización de productos

### SRV-N-01: Fabricantes y Productos
#### Principales operaciones
* Investigar fabricante
* Evaluación de Fabricantes
* Elegir fabricante
* Rechazar fabricante
* Contratar fabricante
* Investigar nuevo producto
* Estudios de mercado
* Elegir producto
* Rechazar producto
* Solicitar cotización de producto
* Añadir producto a contrato de fabricante
* Catálogo de fabricantes y productos
* Históricos de compras de productos
#### Suposiciones y limitaciones del servicio
Limitado a: Seleccionar productos y proveedores incluyendo la contratación, el estudio de la demanda y oferta en el mercado

En el servicio de catálogo se incluye crear y eliminar productos/fabricantes.

### SRV-N-02: Pedidos
#### Principales operaciones
* Consultar Inventarios de cada Bodega
* Generar pedido por bodega
* Consolidar pedido global
* Realizar pedido global
* Distribuir pedido global en bodegas
* Revisar pedido y Devoluciones
* Recibir pedidos en bodega
* Ingresar productos a bodega
* Cargar cuenta por pagar generada por el pedido
* Generar Tablero de control de inventario global y por bodega
#### Suposiciones y limitaciones del servicio
Limitado a: realizar pedidos, almacenarlos, inventariar los productos y fabricantes determinados en el servicio anterior

Este servicio consulta los datos de inventarios del servicio bodegas

La suma de los productos requeridos en cada bodega generan un pedido global.

El fabricante entrega las cantidades que se le indique en las bodegas indicadas.

### SRV-N-03 Envíos
#### Principales operaciones
* Recibir y registrar orden de compra
* Identificar productos en bodegas más cercanas al cliente
* Consolidar el envío
* Preparar envío
* Programar rutas de entrega
* Seguimiento de envíos
* Entregar productos y confirmar envio aceptado
* Recolectar productos devueltos.
#### Suposiciones y limitaciones del servicio
Las órdenes de compra pueden llegar por los distintos canales de autoservicio, de la fuerza de ventas o de pedidos automáticos

El servicio de consolidar se usa cuando la orden de compra requiera productos de diferentes bodegas. Cada bodega cuenta con una zona de consolidación de productos cuando se necesite.

---
## SZ-2.2 Subzona de Relacionamiento con clientes

### SRV-N-04: Clientes
* Recolección y registro de datos del entorno del cliente
* Contratación de clientes
* Registro y clasificación de Cliente
* Seguimiento de clientes
#### Principales operaciones

#### Suposiciones y limitaciones del servicio
Limitado a: realizar pedidos, almacenarlos, inventariar los productos.

### SRV-N-05: Marketing
#### Principales operaciones
* Identificar mercado potencial
* Identificar clientes potenciales
* Visitas de vendedores a clientes
* Marketing Digital
* Mercadeo dirigido

--- 
## SZ-2.3 Subzona de Insights de negocio

### SRV-N-06: Tableros de control
#### Principales operaciones
* Desarrollo de tableros de control
* Extraer resultados
* Entregar resultados a los clientes
* Análisis de inventarios de clientes
* Sugerir próximos pedidos
* Catálogo de productos personalizados
#### Suposiciones y limitaciones del servicio
Limitado a mostrar información relevante del negocio.


### SRV-N-07: Data science
#### Principales operaciones
* Desarrollo de tableros de control
* Extraer resultados
* Entregar resultados a los clientes
* Análisis de inventarios de clientes
* Sugerir próximos pedidos
* Catálogo de productos personalizados
* Desarrollo de tableros de control
* Extraer resultados
* Entregar resultados a los clientes
* Análisis de inventarios de clientes
* Sugerir próximos pedidos
#### Suposiciones y limitaciones del servicio
Limitado a la información almacenada.
