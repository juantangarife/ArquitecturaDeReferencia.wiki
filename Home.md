# Arquitectura de referencia de CCP

## Propósito del documento
Este documento les permite a las partes entender técnicamente la propuesta de construcción de la solución del problema de CCP, esto se realiza a través de las diferentes vistas, cada una de las cuales ilustra un aspecto en particular. Se pretende de esta forma que el documento brinde una visión global y comprensible del diseño general.

## Audiencia del documento
El público al que va dirigido este documento incluye a aquellas personas con conocimiento técnico en modelado de sistemas de información, arquitectura de hardware, arquitecturas de software y arquitecturas de solución

El principal objetivo del documento es dar las guías para que los arquitectos de solución puedan implementar sus soluciones y estén alineados con el negocio

## Modelo de negocio
El modelo de negocio actual de CPP se basa en la propuesta de valor (VP1) de la experiencia de abastecimiento que viven sus clientes del segmento de retailers a los cuales se les garantizan siempre la disponibilidad y stock de productos en tiempos de entrega inigualables, el modelo de negocio propuesto en este documento contempla elementos adicionales que fortalecen y elevan esta primera propuesta como:

* Autoservicios para que los clientes realicen sus pedidos de forma autónoma sin la fuerza de ventas.
* Monitoreo del inventario en las instalaciones de los clientes para realizar pedidos predictivos automáticos con notificación y autorización previa a despacho por parte del cliente.
* Pago de pedidos de manera electrónica y multicanal.

Adicional en el modelo se agrega una nueva propuesta de valor (VP2)  la cual tiene como visión explotar los datos que la compañía ha venido recopilando de sus clientes, productos y fabricantes durante los últimos años, está creada para un nuevo segmento de clientes que ve a los fabricantes como nuevos clientes y no solo como proveedores, la propuesta es brindar Insights sobre el comportamiento de los productos fabricados y las reacciones de los clientes finales en las instalaciones de los retailers, dichos insights permiten a los fabricantes crear factores de diferenciación a su competencia.

A continuación se presentan las propuestas de valor de CPP utilizando el Business Model Canvas, donde los elementos en rojo hacen referencia a la nueva propuesta de valor, sus elementos relacionados y los elementos que fortalecen a la actual.

![Business Canvas Model](imagenes/BusinessCanvasModel.png?fecha=2019-10-12)

## Canvas empresarial
Debido a la diferencia entre la nueva propuesta de valor y los cambios de la actual se realizaron dos “enterprise canvas” a muy alto nivel con eje en cada propuesta del BMC, para fundamentar la identificación de servicios propuestos en esta arquitectura de referencia se realizaron procesos de Back to front, Front to back, sobre las principales transacciones de ambos enterprise canvas y procesos de identificación tipo Bottom up y Top down sobre el BMC.

### VP1: Experiencia en abastecimiento
![VP1: Experiencia en abastecimiento](imagenes/CanvasEmpresarialVP1.png?fecha=2019-10-12)

### VP2: Insights de sus productos y sus clientes
![VP2: Insights de sus productos y sus clientes](imagenes/CanvasEmpresarialVP2.png?fecha=2019-10-12)