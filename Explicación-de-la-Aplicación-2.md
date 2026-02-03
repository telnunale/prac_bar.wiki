# Explicación de la Aplicación (Página 2/2)

## Lógica de Control y Resumen de Gestión
Más allá de la simple toma de datos, la aplicación aplica reglas de negocio para asegurar que la información sea coherente.

## ### 3. El Módulo de "Ver Resumen"
Antes de que un pedido sea grabado permanentemente en el sistema, el camarero tiene la opción de acceder a la pantalla de Detalles del Pedido. Esta etapa es crucial por tres razones:

Verificación de Integridad: Permite repasar con el cliente su pedido (nº de mesa, productos y precios unitarios).

Cálculo de Importes: La aplicación suma automáticamente los precios de cada producto seleccionado, mostrando el total acumulado.

Prevención de Errores: Actúa como una "zona de seguridad". Si el camarero detecta un error en esta pantalla, puede volver atrás sin que se haya generado un registro en la base de datos local.

## 4. Confirmación y Persistencia
Una vez que el pedido se confirma:

El objeto Pedido se envía al PedidosViewModel.

Se limpia la memoria temporal de "productos seleccionados" para dejar la aplicación lista para el siguiente cliente.

La HomeScreen se actualiza automáticamente mostrando el nuevo pedido con su resumen de coste y cantidad de artículos, permitiendo al personal de barra tener una visión global de la carga de trabajo actual de un solo vistazo.