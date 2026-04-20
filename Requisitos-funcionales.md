# A. Módulo de Productos y Fraccionamiento
_es normal vender por bolsa o fraccionado por kilo, para ello debemos gestionar ambos tipos de ventas y la actualizacion del stock despues de cada una_

**planteamos lo siguiente:**

Atributos: SKU/Código de barras, Nombre, Descripción, Marca, Stock Mínimo (para alertas), Precio de Costo, Precio de Venta.

Unidades de Medida: Debemos definir si el producto se vende por unidad o por peso.

# B. Módulo de Vendedores y Comisiones

Atributos del Vendedor: DNI/CUIT, Nombre, Teléfono, Porcentaje de comisión fijo o variable.

Lógica de Comisión: La comisión se debe calcular sobre el total de la venta antes o después de impuestos. Debemos decidir si la comisión se registra en el momento de la venta o al momento del pago.

# C. Módulo de Clientes y Fidelización

Categorización: Tabla de "Niveles de Membresía" (Bronce, Plata, Oro).

Beneficios: ¿Descuento directo en el total? ¿Sistema de puntos por cada $1000 gastados?