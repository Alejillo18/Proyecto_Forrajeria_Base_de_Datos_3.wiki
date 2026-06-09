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
| **GET** | `/activo` | Verifica si el usuario actual tiene un turno abierto en MongoDB. | Todos |
| **POST** | `/apertura` | Crea un nuevo registro de turno en MongoDB con el monto inicial (HU-02). | Todos |
| **POST** | `/:id/cierre` | Cierra el turno en Mongo, invoca la función nativa de Postgres para calcular la sumatoria de efectivo, y computa el cuadre/diferencia (HU-02). | Todos |
| **GET** | `/` | Lista paginada e inmutable de todos los turnos registrados para auditoría financiera. | Administrador |

### 3. Módulo de Inventario (`/api/productos`)
| Método | Endpoint | Descripción | Cache / Persistencia | Roles Autorizados |
| :--- | :--- | :--- | :--- | :--- |
| **GET** | `/` | Retorna el catálogo con soporte de búsqueda predictiva en tiempo real (evade Redis si hay query `?search=...`). | **Redis** (Fallback a MongoDB) | Todos |
| **GET** | `/:id` | Busca un producto por su ID único. | MongoDB Directo | Todos |
| **POST** | `/` | Registra un nuevo producto estructurando stock en bolsas y granel. | Invalida caché de productos en Redis | Administrador |
| **PUT** | `/:id` | Modifica los datos de un producto resguardando la inmutabilidad de su SKU. | Invalida caché de productos en Redis | Administrador |
| **DELETE** | `/:id` | Baja lógica cambiando bandera (`activo = false`). | Invalida caché de productos en Redis | Administrador |
| **POST** | `/actualizar-precios` | Modificación masiva y porcentual de precios atómica (HU-06). | Invalida caché de productos en Redis | Administrador |
| **POST** | `/ajuste/:id` | Procesa mermas o reabastecimientos manuales validando stock límite (HU-07). | Invalida caché de productos en Redis | Administrador |

### 4. Módulo de Ventas y Envíos (`/api/ventas`)
| Método | Endpoint | Descripción | Roles Autorizados |
| :--- | :--- | :--- | :--- |
| **POST** | `/` | Procesa una venta: valida y descuenta stock específico en MongoDB, asienta cabecera/detalle en PostgreSQL mediante transacción relacional ACID (HU-20). | Administrador, Vendedor_Mostrador, Distribuidor |
| **GET** | `/pendientes-comision/:id_usuario` | Lista entregas completadas pendientes de cobro y calcula el acumulado del 10% de comisión (HU-11). | Administrador |
| **PATCH** | `/:id_usuario/liquidar` | Pasa a estado liquidado (`true`) en lote todas las ventas entregadas por el repartidor en PostgreSQL (HU-11). | Administrador |

### 5. Módulo de Clientes (`/api/clientes`)
| Método | Endpoint | Descripción | Cache / Persistencia | Roles Autorizados |
| :--- | :--- | :--- | :--- | :--- |
| **GET** | `/` | Lista paginada (`?page=X&limit=Y`) ordenada de forma descendente. | **Redis** (Fallback a Postgres vía Prisma con soporte BigInt) | Todos |
| **GET** | `/:id` | Busca cliente por UUID único. | PostgreSQL Directo (Prisma ORM) | Todos |
| **POST** | `/` | Crea un nuevo cliente con ID persistido. | Invalida caché de clientes en Redis | Administrador, Vendedor_Mostrador |
| **PUT** | `/:id` | Actualiza un cliente existente por UUID. | Invalida caché de clientes en Redis | Administrador |
| **DELETE** | `/:id` | Baja lógica cambiando bandera (`activo = false`). | Invalida caché de clientes en Redis | Administrador |
| **GET** | `/:id/cuenta-corriente` | Consolida el balance deudor total e historial de tickets pendientes bajo modalidad de fiado (HU-13). | PostgreSQL Directo (Prisma ORM con casteo seguro de BigInt) | Administrador, Vendedor_Mostrador |

### 6. Módulo de Proveedores (`/api/proveedores`)
| Método | Endpoint | Descripción | Cache / Persistencia | Roles Autorizados |
| :--- | :--- | :--- | :--- | :--- |
| **GET** | `/` | Lista paginada (`?page=X&limit=Y`) ordenada desc. | **Redis** (Fallback a Postgres vía Prisma con soporte BigInt) | Todos |
| **GET** | `/:id` | Busca proveedor por UUID único. | PostgreSQL Directo (Prisma ORM) | Todos |
| **POST** | `/` | Registra un nuevo proveedor asignando CUIT. | Invalida caché de proveedores en Redis | Administrador |
| **PUT** | `/:id` | Actualiza datos de un proveedor por su UUID. | Invalida caché de proveedores en Redis | Administrador |
| **DELETE** | `/:id` | Baja lógica cambiando bandera (`activo = false`). | Invalida caché de proveedores en Redis | Administrador |

### 7. Módulo de Reportes (`/api/reportes`)
| Método | Endpoint | Descripción | Cache / Persistencia | Roles Autorizados |
| :--- | :--- | :--- | :--- | :--- |
| **GET** | `/dashboard` | Retorna métricas financieras, ranking de vendedores, alertas de stock crítico, listado de deudores de riesgo y balance de comisiones a pagar. | Consolidado híbrido multibase en paralelo (`Promise.all` contra PostgreSQL y MongoDB) | Administrador |