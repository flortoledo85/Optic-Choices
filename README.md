# Optic Choices

**Proyecto final de Java — aplicación web para una óptica**

Optic Choices es una aplicación de comercio electrónico desarrollada como proyecto académico. Integra un catálogo de productos ópticos, carrito de compras, registro e inicio de sesión de clientes, confirmación e historial de pedidos y un panel de administración. La información se almacena en MySQL y se consulta mediante una API REST desarrollada con Spring Boot.

> **Alcance:** proyecto de demostración para ejecución local. No incluye procesamiento de pagos reales ni está preparado para su despliegue comercial en producción.

## Tecnologías

| Componente | Tecnologías |
| --- | --- |
| Backend | Java 21, Spring Boot 4, Spring Web MVC |
| Persistencia | Spring Data JPA, Hibernate, MySQL 8 |
| Seguridad | Spring Security, JWT (Bearer, HS256), BCrypt, roles `USER` y `ADMIN` |
| Frontend | HTML5, CSS3, JavaScript, Bootstrap |
| Herramientas | Maven Wrapper, VS Code, HeidiSQL / MySQL Workbench, Live Server |

## Funcionalidades

**Tienda y clientes**

- Catálogo de productos con imágenes, descripciones, categorías, búsqueda y existencias disponibles.
- Carrito con selección de cantidades, control visual de stock y cálculo del total.
- Registro de nuevos clientes en MySQL, con contraseña almacenada mediante hash BCrypt y rol `USER` asignado por el servidor.
- Inicio de sesión con JWT y opción de cerrar sesión.
- Confirmación de compras: el backend consulta los precios, valida las cantidades y el stock, registra el pedido con sus líneas y descuenta las existencias mediante una transacción.
- Sección **Mis pedidos**: historial de compras del usuario autenticado.

**Panel administrativo**

- Inicio de sesión del administrador.
- Listado de productos y formulario para dar de alta, modificar y eliminar productos.
- Protección de las operaciones de escritura mediante JWT y rol `ADMIN`.
- Manejo de imágenes por medio de rutas a archivos accesibles desde el frontend; no se implementa una carga de imágenes al servidor.

## Estructura del proyecto

```text
Optic-Choices/
├── optica_backend/
│   ├── pom.xml
│   ├── mvnw.cmd
│   └── src/main/
│       ├── java/com/talentotech/optica_backend/
│       │   ├── config/          # Seguridad, CORS, JWT, administrador inicial
│       │   ├── controller/      # API REST
│       │   ├── dto/             # Datos de entrada y respuesta
│       │   ├── exceptions/      # Excepciones y manejo de errores
│       │   ├── model/           # Entidades JPA
│       │   ├── repository/      # Repositorios de datos
│       │   └── service/         # Lógica de negocio
│       └── resources/application.properties
├── optica_frontend/
│   ├── index.html              # Tienda y clientes
│   ├── script.js
│   ├── style.css
│   ├── admin.html              # Administración de productos
│   ├── admin.js
│   ├── admin.css
│   └── pictures/               # Imágenes de productos
├── Backup-sql/
│   └── optica.sql              # SQL de instalación con datos de ejemplo
└── README.md
```

La ubicación del script SQL corresponde a la versión preparada para la entrega. Los archivos de trabajo históricos o generados (`target/`, ZIP de respaldo, etc.) no son necesarios para ejecutar la aplicación.

## Base de datos

El esquema de MySQL se llama **`optica`**. Contiene las siguientes tablas:

| Tabla | Contenido |
| --- | --- |
| `categoria` | Categorías disponibles |
| `producto` | Nombre, descripción, precio, stock, categoría y ruta de imagen |
| `armazones` | Medidas específicas de los armazones; relación con `producto` |
| `usuario` | Usuario, correo, hash BCrypt, rol, estado y fecha de registro |
| `pedido` | Cliente, correo, fecha y total de la compra |
| `linea_pedido` | Producto, cantidad, precio unitario en el momento de la compra y subtotal |

El registro de cada línea conserva el **precio unitario de la compra**, independientemente de cambios posteriores en el catálogo. El servicio de pedidos valida el stock en el servidor y ejecuta el descuento y la persistencia dentro de una transacción.

### Importar el esquema de ejemplo

El archivo `Backup-sql/optica.sql` contiene la estructura de las tablas y datos iniciales del catálogo. **No incluye cuentas de clientes ni contraseñas reales**: en una instalación nueva se crea el administrador mediante el procedimiento descrito más abajo y los clientes se registran desde la tienda.

Con MySQL 8 en funcionamiento, abrir **HeidiSQL**, conectarse al servidor, cargar `Backup-sql/optica.sql` en una pestaña SQL y ejecutar el script. Este script crea el esquema `optica` si no existe; conviene importarlo en una instalación vacía para evitar duplicaciones.

> La aplicación utiliza `spring.jpa.hibernate.ddl-auto=validate`: Hibernate **valida** las tablas existentes, pero no las crea automáticamente. Por eso hay que importar el SQL antes de iniciar Spring Boot.

## Instalación y ejecución

### Requisitos

- **JDK 21** y **MySQL Server 8**.
- Puerto **3306** disponible para MySQL y **8081** para el backend (configuración local del proyecto).
- Un servidor HTTP local para el frontend, por ejemplo la extensión **Live Server** de VS Code, normalmente en el puerto **5500**.
- El repositorio descargado o clonado con su **Maven Wrapper**; no es necesario instalar Maven por separado.

### 1. Configurar la conexión y JWT

La configuración `application.properties` utiliza el usuario MySQL `root`, la base `optica` y la contraseña tomada de la variable de entorno `DB_PASSWORD`.

En **PowerShell**, en la misma terminal desde la que se iniciará Spring Boot:

```powershell
# Contraseña local de MySQL
$db = Read-Host "Contraseña de MySQL" -AsSecureString
$env:DB_PASSWORD = [System.Net.NetworkCredential]::new("", $db).Password
Remove-Variable db

# Clave JWT para HS256 (32 bytes aleatorios codificados en Base64)
$bytes = New-Object byte[] 32
$rng = [System.Security.Cryptography.RandomNumberGenerator]::Create()
$rng.GetBytes($bytes)
$rng.Dispose()
$env:JWT_SECRET = [Convert]::ToBase64String($bytes)
Remove-Variable bytes, rng
```

No incluir `DB_PASSWORD`, `JWT_SECRET` ni contraseñas en GitHub. Al regenerar `JWT_SECRET`, los tokens emitidos previamente dejan de ser válidos; para conservar sesiones entre reinicios hay que almacenar la clave de forma segura fuera del repositorio.

### 2. Crear un administrador inicial (una sola vez)

Si la tabla `usuario` está vacía, establecer temporalmente estas variables en PowerShell:

```powershell
$env:OPTICA_BOOTSTRAP_ADMIN = "true"
$env:OPTICA_ADMIN_USER = "admin"
$env:OPTICA_ADMIN_EMAIL = "admin@opticchoices.test"

$clave = Read-Host "Contraseña inicial del administrador" -AsSecureString
$env:OPTICA_ADMIN_PASSWORD = [System.Net.NetworkCredential]::new("", $clave).Password
Remove-Variable clave
```

Al iniciar Spring Boot, `CrearAdminInicial` busca ese nombre de usuario y, si aún no existe, crea la cuenta `ADMIN` almacenando un hash BCrypt. El correo de ejemplo `.test` puede reemplazarse por el que corresponda.

Una vez creado el administrador, detener la aplicación y desactivar la inicialización:

```powershell
Remove-Item Env:OPTICA_BOOTSTRAP_ADMIN
Remove-Item Env:OPTICA_ADMIN_USER
Remove-Item Env:OPTICA_ADMIN_EMAIL
Remove-Item Env:OPTICA_ADMIN_PASSWORD
```

El inicio de sesión normal consulta la tabla `usuario`, por lo que esas variables **no se necesitan en ejecuciones posteriores**. Se mantienen `DB_PASSWORD` y `JWT_SECRET`.

### 3. Iniciar el backend

Ubicarse dentro de `optica_backend` y ejecutar:

```powershell
cd optica_backend
.\mvnw.cmd clean compile
.\mvnw.cmd spring-boot:run
```

La API queda disponible en **`http://localhost:8081`**. Para ejecutar las pruebas de Maven, desde esa misma carpeta puede utilizarse ` .\mvnw.cmd test `; los resultados dependen de la configuración local de MySQL y del entorno de pruebas.

### 4. Iniciar el frontend

Abrir `optica_frontend/index.html` mediante **Live Server** (por ejemplo, `http://127.0.0.1:5500/`). Para administrar el catálogo, abrir `optica_frontend/admin.html` desde el mismo servidor local.

El frontend consume la API en `http://localhost:8081`. La configuración CORS del backend contempla `http://127.0.0.1:5500` y `http://localhost:5500`. Si Live Server utiliza otro puerto, será necesario actualizar esa configuración.

## Endpoints de la API REST

| Método | Ruta | Función | Acceso |
| --- | --- | --- | --- |
| `GET` | `/productos` | Listar catálogo; admite filtro opcional `?nombre=...` | Público |
| `GET` | `/productos/{id}` | Consultar un producto | Público |
| `POST` | `/productos` | Crear producto | `ADMIN` |
| `PUT` | `/productos/{id}` | Modificar producto | `ADMIN` |
| `DELETE` | `/productos/{id}` | Eliminar producto | `ADMIN` |
| `POST` | `/auth/registro` | Registrar un cliente | Público |
| `POST` | `/auth/login` | Autenticación y emisión de JWT | Público |
| `POST` | `/pedidos` | Confirmar una compra | JWT requerido |
| `GET` | `/pedidos/mis` | Historial del usuario autenticado | JWT requerido |

Para acceder a una ruta protegida, enviar:

```http
Authorization: Bearer <token_JWT>
```

### Registro de cliente

```http
POST /auth/registro
Content-Type: application/json
```

```json
{
  "nombreUsuario": "cliente_demo",
  "email": "cliente_demo@example.com",
  "clave": "ClaveDeEjemplo123!"
}
```

El servidor asigna el rol `USER`; el cliente no puede elegir un rol administrativo mediante el formulario público.

### Inicio de sesión

```http
POST /auth/login
Content-Type: application/json
```

```json
{
  "usuario": "cliente_demo",
  "clave": "ClaveDeEjemplo123!"
}
```

La respuesta contiene las propiedades `token` y `tipo`, con el token JWT que se utiliza para las operaciones autenticadas.

### Confirmación de pedido

```http
POST /pedidos
Authorization: Bearer <token_JWT>
Content-Type: application/json
```

```json
{
  "usuario": "cliente_demo",
  "email": "cliente_demo@example.com",
  "lineas": [
    { "productoId": 1, "cantidad": 2 },
    { "productoId": 3, "cantidad": 1 }
  ]
}
```

El controlador obtiene el usuario y el correo desde la cuenta asociada al JWT, **no confía en los valores enviados por el navegador**. Los precios, el total y las existencias se verifican en el backend. El carrito se vacía únicamente cuando se confirma la compra.

### Historial de compras

```http
GET /pedidos/mis
Authorization: Bearer <token_JWT>
```

Devuelve los pedidos del usuario autenticado con fecha, total y líneas de productos.

## Pruebas realizadas durante el desarrollo

Se comprobó manualmente en entorno local:

- Alta de clientes e inicio de sesión desde el frontend.
- Inicio de sesión del administrador y autorización para administrar productos.
- Alta, edición y eliminación de productos mediante el panel administrativo.
- Confirmación de un pedido desde el carrito y registro de sus líneas en MySQL.
- Descuento de stock tras la compra.
- Visualización de los pedidos del cliente desde «Mis pedidos».

Estas son **pruebas funcionales manuales**; no constituyen una cobertura completa de pruebas automatizadas ni una auditoría de seguridad.

## Consideraciones y mejoras futuras

- La interfaz administrativa permite crear productos genéricos. El modelo contempla medidas especiales para armazones, pero el formulario todavía no las solicita.
- El frontend conserva temporalmente el JWT en `sessionStorage`; no se implementó un mecanismo de renovación automática.
- El catálogo utiliza imágenes referenciadas por rutas; no incorpora una plataforma de almacenamiento de imágenes.
- No existe una pasarela de pagos, gestión de envíos ni confirmación de cobro.
- Como proyecto académico, antes de cualquier despliegue público serían necesarias mejoras de validación, seguridad, manejo de errores y pruebas automatizadas.

## Autoría

Proyecto desarrollado para la entrega final del curso de Java / Spring Boot de Talento Tech.
