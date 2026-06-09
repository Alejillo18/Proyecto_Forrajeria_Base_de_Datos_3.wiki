# Casos de uso:

## Indice:
* [Épica 1: Gestión de Turnos y Caja (Arqueo) (HU-01 / HU-02)](#gestión-de-turnos-y-caja-arqueo)
* [Épica 2: Gestión de Inventario y Catálogo (HU-03 / HU-07)](#gestión-de-inventario-y-catálogo)
* [Épica 3: Gestión de Ventas en Mostrador (HU-08 / HU-09)](#gestión-de-ventas-en-mostrador)
* [Épica 4: Gestión de Ventas por Distribución (HU-10 / HU-11)](#gestión-de-ventas-por-distribución)
* [Épica 5: Gestión de Clientes y Fidelización (HU-12 / HU-13)](#gestión-de-clientes-y-fidelización)
* [Epica 5: Gestión de Proveedores y Logística de Stock(HU-14 / HU-16)](#gestión-de-proveedores-y-logística-de-stock)
* [Epica 6: Gestión de Despacho y Logística(HU-17)](#gestión-de-despacho-y-logística)
* [Epica 7: Sistema de Alertas de Negocio(HU-18)](#sistema-de-alertas-de-negocio)
* [Epica 8: Gestión de Usuarios, Sesiones y Roles(HU-19 / (HU-20))](#gestión-de-usuarios-sesiones-y-roles)

***

## Gestión de Turnos y Caja (Arqueo)

### HU-01: Apertura de Turno y Caja:
* Como Vendedor (Mostrador o Distribuidor)
* Quiero registrar la apertura de mi turno ingresando el monto inicial de efectivo
* Para que el sistema pueda calcular el saldo esperado al final del día y separar mis ventas de las de otros turnos

### _Criterios de aceptacion:_
* Debe solicitar obligatoriamente un monto inicial (fondo de caja para cambio)
* El sistema debe registrar automáticamente la fecha y hora exacta de apertura
* No debe permitir realizar ventas si no existe un turno abierto para ese usuario
* Un usuario no puede abrir un turno si ya tiene uno activo

***

### HU-02: Cierre de Turno y Arqueo de Caja:
* Como Vendedor / Administrador
* Quiero realizar el cierre de mi turno ingresando el efectivo físico final
* Para detectar posibles diferencias (faltantes o sobrantes) de dinero y rendir cuentas

### _Criterios de aceptacion:_
* El sistema debe calcular automáticamente el Saldo Esperado (Saldo Inicial + Ventas en Efectivo - Egresos)
* El usuario debe ingresar el Saldo Real (lo que cuenta físicamente en la caja)
* El sistema debe mostrar la Diferencia de Caja (Saldo Real - Saldo Esperado)
* Al cerrar, el sistema debe generar un resumen con el total de ventas discriminado por método de pago
* Una vez cerrado el turno, el usuario ya no puede editar ni agregar ventas a ese período

***

## Gestión de Inventario y Catálogo

### HU-03: Alta de productos:
* Como administrador
* Quiero registrar productos especificando su unidad de medida(kg,libras,bolsa)
* Para que el sistema permita ventas de cantidades no enteras

### _Criterios de aceptacion:_
* Debe permitir ingresar precio de costo y precio de venta, como asi tambien stock minimo
* Debe permitir asociar un proveedor existente
* Debe validar sku unico
* Debe contar con conversion de unidades (si compramos bolsas y se vende fraccionado permitir el pasaje a kilos)
* Debe registrar el movimiento con todos los datos

***

### HU-04: Control de stock minimo:
* Como administrador
* Quiero que el sistema alerte cuando un producto alcance su stock minimo
* Para evitar quiebres de stock y realizar pedidos a tiempo

### _Criterios de aceptacion:_
* Debe permitir multiples alertas, si uno o mas productos llegan a ese punto

***

### HU-05: Reabastecimiento de stock:
* Como administrador
* Quiero registrar el ingreso de productos ya existentes in el inventario
* Para mantener actualizado el stock disponible y registrar cambios en precios de costo

### _Criterios de aceptacion:_
* Debe permitir buscar productos por sku o nombre
* Debe permitir ingresar la cantidad recibida
* Debe permitir actualizar precios, si el precio de costo difiere al actual, ya sea en base a un margen o a un valor como asi poder mantenerlo
* Debe permitir registrar al proveedor que nos realizo esta venta
* Debe actualizar automaticamente el stock del/los productos tras confirmarse la operacion
* Debe permitir el ingreso de una unidad (bolsa por ejemplo) y convertirlo en otra como kilos si el producto previamente se vende fraccionado
* Debe registrar el movimiento con todos los datos

***

### HU-06: Edicion y actualizacion de productos:
* Como administrador
* Quiero modificar los datos de un producto existente (nombre,descripcion, precio de venta o stock minimo)
* Para mantener el catalogo actualizado ante cambios de mercado o errores de carga inicial

### _Criterios de aceptacion:_
* Debe permitir la actualizacion masiva de precios segun un margen porcentual
* Debe permitir, luego de un cambio de precio de venta, el nuevo margen porcentual de ganancia
* Debe registrarse este movimiento

***

### HU-07: Ajuste de inventario(Salidas no comerciales):
* Como administrador
* Quiero realizar ajustes manuales de stock especificando un motivo
* Para que el stock fisico coincida siempre con el stock del sistema sin necesidad de simular una venta falsa

### _Criterios de aceptacion:_
* Debe permitir establecer un motivo de forma obligatoria (ya sea seleccionando y escribiendo para mas detalles)
* Debe permitir elegir un precio de salida, al costo o precio de venta.
* Debe registrarse cada ajuste
* No se debe permitir dejar productos en stock_minimo o menos luego del ajuste si es de algun motivo de salida para un empleado o regalo

***

## Gestión de ventas en mostrador

### HU-08: Venta rápida minorista:
* Como Vendedor de Mostrador.
* Quiero procesar una venta buscando productos por SKU o nombre.
* Para emitir el comprobante y cobrar al cliente en el acto.

### _Criterios de Aceptación:_
* Debe permitir la carga masiva de ítems mediante lector de barras (SKU).
* Debe calcular el total automáticamente y permitir elegir el método de pago.
* Al confirmar, debe persistir en Ventas con estado_pago = 'Pagado', ademas de actualizar el stock de forma correcta.

*** 

### HU-09: Venta en espera (Multiticket):
* Como Vendedor de Mostrador.
* Quiero dejar una venta en suspenso para atender a otro cliente.
* Para no bloquear la fila de espera si un cliente olvida buscar un producto.

*** 

## Gestión de ventas por distribución

### HU-10: Registro de preventa y logística:
* Como Vendedor-Distribuidor.
* Quiero cargar un pedido vinculándolo a una dirección de entrega.
* Para que el sistema notifique a depósito y se prepare el envío.

### _Criterios de Aceptación:_
* Debe crear automáticamente el registro en la tabla Envios como 'Pendiente'.
* Debe permitir marcar la venta como 'Pendiente' de pago si el distribuidor no cobra en el momento.
* Debe actualizar el stock de forma correcta.

***

### HU-11: Liquidación de comisiones de venta:
* Como Administrador.
* Quiero visualizar las ventas asociadas a un distribuidor que no han sido liquidadas.
* Para proceder al pago de comisiones y marcar comision_liquidada = true.

***

## Gestión de Clientes y Fidelización

### HU-12: Alta y segmentación de clientes:
* Como Administrador.
* Quiero registrar clientes con sus datos de contacto y asignarles una membresía.
* Para que el sistema les aplique beneficios automáticamente en cualquier canal de venta.

***

### HU-13: Control de Cuenta Corriente (Fiado):
* Como Administrador.
* Quiero ver el historial de ventas pendientes de pago de un cliente específico.
* Para registrar abonos a su deuda y actualizar su estado_pago.

***

## Gestión de Proveedores y Logística de Stock

### HU-14: Gestión de legajo de Proveedores:
* Como Administrador
* Quiero registrar y administrar los datos de los proveedores (CUIT, Razón Social, Contacto, Teléfono)
* Para mantener centralizada la información de origen de la mercadería y agilizar los pedidos de reposición

### _Criterios de aceptacion:_
* Debe validar que el CUIT sea único en el sistema antes de registrar.
* Debe permitir asociar múltiples productos del catálogo a un mismo proveedor.
* Debe ofrecer un buscador rápido por nombre de empresa o CUIT.

***

### HU-15: Órdenes de Compra y Recepción Automatizada:
* Como Administrador / Encargado de Depósito
* Quiero generar una orden de compra digital para un proveedor y registrar su recepción cuando llegue el pedido
* Para automatizar el incremento de stock masivo sin necesidad de cargar producto por producto manualmente

### _Criterios de aceptacion:_
* El sistema debe permitir seleccionar un proveedor y listar solo los productos vinculados a él.
* Al recibir el pedido físico, el usuario debe poder confirmar la recepción total o parcial de las cantidades solicitadas.
* Al confirmar la recepción, el sistema debe impactar automáticamente el `stock_actual` de los productos e inyectar los registros correspondientes en `Movimientos_Stock` con el tipo "Ingreso por Compra".

***

### HU-16: Auditoría e Historial de Movimientos de Stock:
* Como Administrador
* Quiero visualizar el historial cronológico de movimientos de un producto específico
* Para auditar las razones exactas por las cuales el stock subió o bajó (Ventas, Ingresos por proveedor, Ajustes por rotura/consumo)

### _Criterios de aceptacion:_
* Debe permitir filtrar los movimientos por rango de fechas y por `tipo_movimiento` (Venta, Ingreso, Ajuste).
* Cada registro del historial debe mostrar de forma obligatoria: fecha/hora exacta, cantidad alterada, stock resultante posterior al movimiento, usuario que realizó la acción y el motivo detallado.

***

## Gestión de Despacho y Logística

### HU-17: Control de estados del envío:
* Como Encargado de Depósito / Distribuidor
* Quiero actualizar el estado de las entregas a domicilio (Pendiente -> En Viaje -> Entregado / Rechazado)
* Para garantizar el control de la mercadería que salió del local y coordinar las hojas de ruta

### _Criterios de aceptacion:_
* Al cambiar a 'En Viaje', el sistema debe registrar qué Distribuidor retiró la mercadería.
* Si el estado cambia a 'Entregado', se debe registrar la fecha y hora exacta de finalización.
* Si el estado cambia a 'Rechazado', el sistema debe exigir un motivo obligatorio (ej: "No había nadie") y ofrecer la opción de devolver automáticamente la mercadería al `stock_actual` mediante un registro en `Movimientos_Stock` tipo 'Devolución'.

***

## Sistema de Alertas de Negocio

### HU-18: Panel de notificaciones críticas:
* Como Administrador
* Quiero visualizar en un panel centralizado los productos en estado crítico de stock y las deudas vencidas
* Para tomar acciones comerciales rápidas sin tener que buscar reporte por reporte

### _Criterios de aceptacion:_
* El sistema debe mostrar un indicador visual (badge/alerta roja) en la barra de navegación si existen productos con `stock_actual <= stock_minimo`.
* Debe permitir filtrar las alertas por proveedor para agilizar el armado de la orden de compra en el momento.


***

## Gestión de Usuarios, Sesiones y Roles

### HU-19: Autenticación y Control de Sesión:
* Como Usuario del sistema (Administrador, Vendedor, Distribuidor)
* Quiero iniciar sesión con mis credenciales (Email/Usuario y Contraseña)
* Para acceder a las funcionalidades del sistema correspondientes a mi puesto de trabajo de forma segura

### _Criterios de aceptacion:_
* **Seguridad de Datos:** Las contraseñas deben almacenarse en la base de datos de forma encriptada (hashing). No se permiten contraseñas en texto plano.
* **Persistencia Segura:** Al iniciar sesión correctamente, el sistema debe generar un token de acceso seguro (JWT) con un tiempo de expiración definido.
* **Control de Estado:** Si un usuario intenta ingresar a cualquier URL del sistema sin haber iniciado sesión, el frontend debe redirigirlo automáticamente a la pantalla de Login.
* **Cierre de Sesión:** El usuario debe poder destruir su sesión de forma manual, invalidando el acceso en el dispositivo actual.

***

### HU-20: Autorización basada en Roles (RBAC):
* Como Sistema
* Quiero restringir el acceso a los módulos, pantallas y endpoints según el rol asignado al usuario
* Para garantizar que cada empleado interactúe únicamente con la información necesaria para sus tareas y proteger los datos sensibles del negocio

### _Criterios de aceptacion:_
* **Restricción en Frontend (React):** 
    * El menú de navegación debe ocultar las pestañas de "Proveedores", "Ajustes de Inventario" y "Reportes de Comisiones" si el usuario logueado tiene el rol de Vendedor o Distribuidor.
* **Restricción en Backend (Node.js/Express):**
    * Los endpoints críticos (ej: `DELETE /productos`, `GET /reportes/ganancias`, `PUT /vendedores/comisiones`) deben contar con un middleware que valide el rol del token. Si un usuario sin rol 'Administrador' intenta consultarlos, la API debe responder con un error de autorización (`403 Forbidden`).
* **Dinámica de Venta:** El sistema debe asociar automáticamente el `id` del usuario logueado a la venta o turno que se esté iniciando, evitando la selección manual de quién opera la caja.