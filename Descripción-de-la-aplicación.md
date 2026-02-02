
# 💡 Explicación de la Aplicación (Página 1/2)

**Flujo Operativo**: Del Cliente a la Confirmación

1. Identificación y Apertura de Mesa
Al iniciar la jornada, el camarero visualiza la HomeScreen con todos los pedidos activos. Para abrir un nuevo servicio:

Se pulsa el botón flotante "Nuevo Pedido".

El sistema solicita el número de mesa. Esta es la clave única de cada servicio.

Validación en tiempo real: Si el usuario intenta abrir una mesa que ya aparece en la lista principal, el sistema mostrará un SnackBar de error, impidiendo la duplicidad de cuentas y posibles confusiones en el cobro.

2. Comanda Digital Dinámica
Una vez identificada la mesa, se accede al módulo de Selección de Productos:

Se despliega una lista de productos cargada desde el catálogo.

Al pulsar sobre un producto, este se añade automáticamente al pedido. Un icono visual de "check" verde confirma la selección.

Corrección sobre la marcha: Si el cliente cambia de opinión, pulsar de nuevo sobre el producto lo elimina de la lista actual, actualizando el estado de la aplicación instantáneamente.