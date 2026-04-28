# Casos de uso:
## Indice:
* [Épica 1: Gestión de inventario y catalogo (HU-01 / HU-05)](#gestión-de-inventario-y-catálogo)
* [Épica 2: Gestión de Ventas en Mostrador (HU-06)](#gestión-de-ventas-en-mostrador)

***

## Gestión de Inventario y Catálogo

### HU-01: Alta de productos:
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

### HU-02: Control de stock minimo:
* Como administrador
* Quiero que el sistema alerte cuando un producto alcance su stock minimo
* Para evitar quiebres de stock y realizar pedidos a tiempo

### _Criterios de aceptacion:_
* Debe permitir multiples alertas, si uno o mas productos llegan a ese punto

***

### HU-03: Reabastecimiento de stock:
* Como administrador
* Quiero registrar el ingreso de productos ya existentes en el inventario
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

### HU-04: Edicion y actualizacion de productos :
* Como administrador
* Quiero modificar los datos de un producto existente (nombre,descripcion, precio de venta o stock minimo)
* Para mantener el catalogo actualizado ante cambios de mercado o errores de carga inicial

### _Criterios de aceptacion:_
* Debe permitir la actualizacion masiva de precios segun un margen porcentual
* debe permitir, luego de un cambio de precio de venta, el nuevo margen porcentual de ganancia
* Debe registrarse este movimiento

***

### HU-05: Ajuste de inventario(Salidas no comerciales):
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


