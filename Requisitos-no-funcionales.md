## Requisitos No Funcionales (RNF)

## 1. Seguridad y Autenticación
* **RNF-01 (Encriptación de Credenciales):** Las contraseñas de los usuarios deben ser cifradas en el Backend antes de su persistencia en PostgreSQL utilizando el algoritmo **bcrypt** con un factor de costo mínimo de 10.
* **RNF-02 (Manejo de Sesiones con JWT):** La autenticación se gestionará mediante **JSON Web Tokens (JWT)**. El token debe ser firmado de forma segura en el servidor, tener un tiempo de expiración máximo de 8 horas y ser enviado al frontend mediante cookies seguras (`HttpOnly`, `Secure` y `SameSite=Strict`) para mitigar ataques XSS y CSRF.
* **RNF-03 (Inmutabilidad del SKU):** Por diseño de integridad de datos, el campo `sku` en la capa de la API será tratado como de solo lectura (`Readonly`) tras su creación, asegurando la integridad referencial histórica del inventario.

## 2. Fiabilidad e Integridad de Datos
* **RNF-04 (Transaccionalidad en Operaciones Críticas):** Procesos complejos como la confirmación de una venta o el reabastecimiento con conversión automática de unidades deben ejecutarse bajo **Transacciones SQL nativas a través de Prisma ORM (`prisma.$transaction`)**. Si alguna de las operaciones falla, toda la operación debe hacer un *rollback* automático.
* **RNF-05 (Precisión Matemática en Decimales):** Debido a que JavaScript presenta problemas nativos de precisión con números de punto flotante, todos los cálculos financieros y de fraccionamiento de kilos en el backend se procesarán utilizando tipos de datos numéricos exactos o librerías especializadas (como `big.js` o `decimal.js`) antes de guardarse en las columnas `decimal` de PostgreSQL.

## 3. Eficiencia y Rendimiento
* **RNF-06 (Tiempo de Respuesta del Buscador):** La búsqueda predictiva de productos en el Punto de Venta no debe demorar más de 200 milisegundos en retornar resultados. Para lograrlo, en el frontend (**Angular**) se utilizarán los operadores de **RxJS** (`debounceTime` y `distinctUntilChanged`) en el flujo del formulario para evitar saturar a la API.
* **RNF-07 (Arquitectura en Capas en el Backend):** El backend con Node.js y Express se estructurará bajo el patrón de **Arquitectura en Capas (Controladores, Servicios, Repositorios/Modelos)**, aislando la lógica de negocio del transporte HTTP.

## 4. Usabilidad e Interfaz
* **RNF-08 (Operabilidad sin Mouse):** La interfaz del Punto de Venta (**Angular**) debe estar diseñada para operarse en un 90% mediante atajos de teclado globales gestionados a través de **HostListeners**, optimizando los tiempos de atención.
* **RNF-09 (Diseño Responsive y Arquitectura):** El frontend debe ser totalmente *responsive* y estructurado mediante **Lazy Loading** por módulos para asegurar cargas instantáneas, optimizando el rendimiento especialmente para el Distribuidor en dispositivos móviles en calle.