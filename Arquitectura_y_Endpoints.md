## Diseño de la Interfaz de Programación (Diccionario de Endpoints de la API)

Todos los endpoints listados a continuación (a excepción de la autenticación pública) requieren la validación previa del token de acceso mediante el middleware `verifyToken` (`Authorization: Bearer <token>`).

### 1. Módulo de Autenticación (`/api/auth`)
| Método | Endpoint | Descripción | Roles Autorizados |
| :--- | :--- | :--- | :--- |
| **POST** | `/login` | Valida credenciales contra PostgreSQL mediante Prisma, genera y retorna el JWT. | Público |
| **POST** | `/logout` | Invalida la sesión actual del usuario. | Todos |

### 2. Módulo de Caja y Turnos (`/api/turnos`)
| Método | Endpoint | Descripción | Roles Autorizados |
| :--- | :--- | :--- | :--- |
| **POST** | `/apertura` | Crea un nuevo registro de turno en MongoDB con el monto inicial. | Todos |
| **POST** | `/cierre` | Llama al SP de PostgreSQL para calcular ventas, cierra en Mongo y arroja cuadre. | Todos |
| **GET** | `/activo` | Verifica si el usuario actual tiene un turno abierto en MongoDB. | Todos |

### 3. Módulo de Inventario (`/api/productos`)
| Método | Endpoint | Descripción | Cache / Persistencia | Roles Autorizados |
| :--- | :--- | :--- | :--- | :--- |
| **GET** | `/` | Retorna el catálogo completo con soporte de búsqueda insensitive por nombre/SKU. | **Redis** (Fallback a MongoDB) | Todos |
| **GET** | `/:id` | Busca un producto por su ID único. | MongoDB Directo | Todos |
| **POST** | `/` | Registra un nuevo producto estructurando stock en bolsas y granel (HU-03). | Invalida caché de productos en Redis | Administrador |
| **PUT** | `/:id` | Modifica los datos de un producto (HU-06). | Invalida caché de productos en Redis | Administrador |
| **DELETE** | `/:id` | Baja lógica cambiando bandera (`activo = false`). | Invalida caché de productos en Redis | Administrador |
| **POST** | `/reabastecer/:id` | Incrementa stock por compra convirtiendo bolsas a kilos (HU-05). | Invalida caché de productos en Redis | Administrador |

### 4. Módulo de Ventas y Envíos (`/api/ventas`)
| Método | Endpoint | Descripción | Roles Autorizados |
| :--- | :--- | :--- | :--- |
| **POST** | `/` | Procesa una venta: valida y descuenta stock específico en MongoDB, asienta cabecera/detalle en PostgreSQL mediante transacción relacional. | Administrador, Vendedor_Mostrador, Distribuidor |
| **GET** | `/pendientes-comision`| Lista ventas no liquidadas de los distribuidores (HU-11). | Administrador |
| **PATCH** | `/:id/liquidar` | Marca la comisión de una venta como liquidada en PostgreSQL. | Administrador |
| **PATCH** | `/envios/:id/estado`| Actualiza el estado de la logística (Pendiente/En Viaje/etc).| Administrador, Distribuidor |

### 5. Módulo de Clientes (`/api/clientes`)
| Método | Endpoint | Descripción | Cache / Persistencia | Roles Autorizados |
| :--- | :--- | :--- | :--- | :--- |
| **GET** | `/` | Lista paginada (`?page=X&limit=Y`) ordenada desc. | **Redis** (Fallback a Postgres vía Prisma con soporte BigInt) | Todos |
| **GET** | `/:id` | Busca cliente por UUID único. | PostgreSQL Directo (Prisma ORM) | Todos |
| **POST** | `/` | Crea un nuevo cliente con ID persistido. | Invalida caché de clientes en Redis | Administrador, Vendedor_Mostrador |
| **PUT** | `/:id` | Actualiza un cliente existente por UUID. | Invalida caché de clientes en Redis | Administrador |
| **DELETE** | `/:id` | Baja lógica cambiando bandera (`activo = false`). | Invalida caché de clientes en Redis | Administrador |
| **GET** | `/:id/cuenta-corriente`| Historial relacional de deudas (HU-13). | PostgreSQL Directo (Prisma ORM) | Administrador, Vendedor_Mostrador |

### 6. Módulo de Proveedores (`/api/proveedores`)
| Método | Endpoint | Descripción | Cache / Persistencia | Roles Autorizados |
| :--- | :--- | :--- | :--- | :--- |
| **GET** | `/` | Lista paginada (`?page=X&limit=Y`) ordenada desc. | **Redis** (Fallback a Postgres vía Prisma con soporte BigInt) | Todos |
| **GET** | `/:id` | Busca proveedor por UUID único. | PostgreSQL Directo (Prisma ORM) | Todos |
| **POST** | `/` | Registra un nuevo proveedor asignando CUIT (HU-14).| Invalida caché de proveedores en Redis | Administrador |
| **PUT** | `/:id` | Actualiza datos de un proveedor por su UUID. | Invalida caché de proveedores en Redis | Administrador |
| **DELETE** | `/:id` | Baja lógica cambiando bandera (`activo = false`). | Invalida caché de proveedores en Redis | Administrador |

### 7. Módulo de Reportes (`/api/reportes`)
| Método | Endpoint | Descripción | Cache / Persistencia | Roles Autorizados |
| :--- | :--- | :--- | :--- | :--- |
| **GET** | `/dashboard` | Retorna métricas de facturación, métodos de pago, ranking de vendedores y alertas de stock crítico. | Consolidado híbrido (PostgreSQL + MongoDB) | Administrador |