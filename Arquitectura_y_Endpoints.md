## Diseño de la Interfaz de Programación (Diccionario de Endpoints de la API)

Todos los endpoints listados a continuación (a excepción de la autenticación pública) requieren la validación previa del token de acceso mediante el middleware `verifyToken` (`Authorization: Bearer <token>`).

### 1. Módulo de Autenticación (`/api/auth`)
| Método | Endpoint | Descripción | Roles Autorizados |
| :--- | :--- | :--- | :--- |
| **POST** | `/login` | Valida credenciales, genera y retorna el JWT. | Público |
| **POST** | `/logout` | Invalida la sesión actual del usuario. | Todos |

### 2. Módulo de Caja y Turnos (`/api/turnos`)
| Método | Endpoint | Descripción | Roles Autorizados |
| :--- | :--- | :--- | :--- |
| **POST** | `/apertura` | Crea un nuevo registro de turno con el monto inicial. | Todos |
| **POST** | `/cierre` | Realiza los cálculos de arqueo y cierra el turno activo. | Todos |
| **GET** | `/activo` | Verifica si el usuario actual tiene un turno abierto. | Todos |

### 3. Módulo de Inventario (`/api/productos`)
| Método | Endpoint | Descripción | Roles Autorizados |
| :--- | :--- | :--- | :--- |
| **GET** | `/` | Retorna el catálogo completo (soporta filtros por nombre/SKU). | Todos |
| **POST** | `/` | Registra un nuevo producto en el sistema (HU-03). | Administrador |
| **PUT** | `/:id` | Modifica los datos inmutables de un producto (HU-06). | Administrador |
| **POST** | `/reabastecer` | Incrementa stock por compra con conversión a kilos (HU-05). | Administrador |
| **POST** | `/ajuste` | Registra una salida/entrada no comercial con motivo (HU-07). | Administrador |

### 4. Módulo de Ventas y Envíos (`/api/ventas`)
| Método | Endpoint | Descripción | Roles Autorizados |
| :--- | :--- | :--- | :--- |
| **POST** | `/` | Registra una venta, descuenta stock y genera envío si aplica. | Vendedor, Distribuidor |
| **GET** | `/pendientes-comision`| Lista ventas no liquidadas de los distribuidores (HU-11). | Administrador |
| **PATCH** | `/:id/liquidar` | Marca la comisión de una venta como liquidada. | Administrador |
| **PATCH** | `/envios/:id/estado`| Actualiza el estado de la logística (Pendiente/En Viaje/etc).| Administrador, Distribuidor |

### 5. Módulo de Clientes (`/api/clientes`)
| Método | Endpoint | Descripción | Cache / Persistencia | Roles Autorizados |
| :--- | :--- | :--- | :--- | :--- |
| **GET** | `/` | Lista paginada (`?page=X&limit=Y`). | **Redis** (Fallback a Postgres) | Todos |
| **GET** | `/:id` | Busca cliente por ID interno. | PostgreSQL Directo | Todos |
| **POST** | `/` | Crea un nuevo cliente. | Invalida caché de clientes | Administrador, Vendedor_Mostrador |
| **PUT** | `/:id` | Actualiza un cliente existente. | Invalida caché de clientes | Administrador |
| **DELETE** | `/:id` | Borrado lógico (`activo = false`). | Invalida caché de clientes | Administrador |
| **GET** | `/:id/cuenta-corriente`| Historial de deudas (HU-13). | PostgreSQL Directo | Administrador, Vendedor_Mostrador |

### 6. Módulo de Proveedores (`/api/proveedores`)
| Método | Endpoint | Descripción | Cache / Persistencia | Roles Autorizados |
| :--- | :--- | :--- | :--- | :--- |
| **GET** | `/` | Lista paginada (`?page=X&limit=Y`). | **Redis** (Fallback a Postgres) | Todos |
| **GET** | `/:id` | Busca proveedor por ID interno. | PostgreSQL Directo | Todos |
| **POST** | `/` | Registra un nuevo proveedor (HU-14).| Invalida caché de proveedores | Administrador |
| **PUT** | `/:id` | Actualiza datos de un proveedor. | Invalida caché de proveedores | Administrador |
| **DELETE** | `/:id` | Borrado lógico (`activo = false`). | Invalida caché de proveedores | Administrador |