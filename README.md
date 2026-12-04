# 🥜 BECS Frutos Secos — Frontend (React + Next.js)

Tienda web de **BECS Frutos Secos** hecha con **React 19** y **Next.js 16**, conectada a los microservicios Spring Boot del proyecto **FrutosSecosBECS** a través de un **API Gateway** con autenticación **JWT**.

La aplicación tiene tres vistas según el rol del usuario:

| Rol | Qué puede hacer |
|---|---|
| **Cliente** | Ver productos, filtrar por categoría, usar el carrito y registrar pedidos |
| **Vendedor** | Ver el listado y el detalle de productos y pedidos (solo lectura) |
| **Administrador** | CRUD de productos, gestionar pedidos, ver clientes y usuarios |

---

## 📑 Contenido

1. [Tecnologías](#-tecnologías)
2. [Requisitos](#-requisitos)
3. [Instalación y ejecución](#-instalación-y-ejecución)
4. [Variables de entorno](#-variables-de-entorno)
5. [Estructura del proyecto](#-estructura-del-proyecto)
6. [Conexión con el backend](#-conexión-con-el-backend)
7. [Autenticación y roles](#-autenticación-y-roles)
8. [Páginas](#-páginas)
9. [Pruebas](#-pruebas)
10. [Solución de problemas](#-solución-de-problemas)

---

## 🛠 Tecnologías

| Tecnología | Versión | Uso |
|---|---|---|
| React | 19.3 | Componentes e interfaz |
| Next.js | 16.4 (App Router, Turbopack) | Rutas, renderizado y build |
| TypeScript | 5 (modo estricto) | Tipado de datos y componentes |
| Bootstrap | 5.3 (CDN) | Estilos y componentes visuales |
| Font Awesome | CDN | Íconos |
| `fetch` (nativo) | — | Peticiones HTTP al backend |
| QUnit | 3 | Pruebas unitarias de los validadores |
| ESLint | 9 | Revisión de código |

---

## 📋 Requisitos

- **Node.js 20** o superior y **npm**.
- El **backend levantado** (repositorio `FrutosSecosBECS-Fuenzalida-Rojas-005D`):
  - MySQL (XAMPP) con la base `db_seguridad` importada desde `db_seguridad.sql`.
  - Los microservicios y el **API Gateway en `http://localhost:9090`**.
  - El Gateway debe permitir CORS desde `http://localhost:3000`, configurado en `api-gateway/src/main/resources/application.yml`.

---

## 🚀 Instalación y ejecución

La aplicación está en la carpeta **`becs/`**.

```bash
git clone <URL-del-repositorio>
cd Fullstack-2-Evaluacion/becs
npm install
npm run dev
```

Abrir **http://localhost:3000**.

### Scripts disponibles

| Comando | Qué hace |
|---|---|
| `npm run dev` | Servidor de desarrollo con recarga automática (puerto 3000) |
| `npm run build` | Compila la versión de producción |
| `npm run start` | Ejecuta la versión compilada (requiere `build` antes) |
| `npm run lint` | Revisa el código con ESLint |

---

## ⚙️ Variables de entorno

Por defecto el frontend apunta a `http://localhost:9090/api/v1`. Para cambiarlo, copiar `.env.example` como `.env.local`:

```env
NEXT_PUBLIC_API_URL=http://localhost:9090/api/v1
```

> En Next.js, las variables que usa el navegador deben empezar con `NEXT_PUBLIC_`. Después de cambiarla hay que reiniciar `npm run dev`. `.env.local` no se sube a GitHub.

---

## 📁 Estructura del proyecto

```
Fullstack-2-Evaluacion/
├── index.html, productos.html, registro.html, estilo.css   ← versión HTML de la Evaluación 1
└── becs/                                                   ← aplicación React + Next.js
    ├── lib/
    │   └── api.ts                  ← TODA la comunicación con el backend
    ├── components/
    │   ├── Navegacion.tsx          ← menú según el rol
    │   ├── RutaProtegida.tsx       ← redirige si el rol no tiene acceso
    │   ├── Panel.tsx               ← tablas, detalles y ventana modal de los paneles
    │   └── CategoriasInicio.tsx    ← categorías del inicio cargadas desde la BD
    ├── app/                        ← cada carpeta es una ruta (App Router)
    │   ├── layout.tsx              ← estructura común: navbar, footer, Bootstrap
    │   ├── page.tsx                ← /           inicio
    │   ├── productos/page.tsx      ← /productos  catálogo con filtros
    │   ├── carrito/page.tsx        ← /carrito    carrito y compra
    │   ├── login/page.tsx          ← /login
    │   ├── registro/page.tsx       ← /registro
    │   ├── vendedor/page.tsx       ← /vendedor   panel del vendedor
    │   ├── admin/page.tsx          ← /admin      panel del administrador
    │   ├── tests/page.tsx          ← /tests      pruebas QUnit
    │   ├── validadoresBecs.js      ← validaciones de formularios
    │   └── globals.css             ← estilos y colores de la marca
    ├── public/img/                 ← imágenes de los productos
    ├── .env.example
    └── package.json
```

---

## 🔌 Conexión con el backend

Todas las peticiones pasan por **una sola función**, `api()`, en `becs/lib/api.ts`. Las páginas nunca usan `fetch` directamente.

```ts
// Ejemplo desde una página
const productos = await api<ProductoApi[]>("/productos", { autenticar: false });

await api("/pedidos", { method: "POST", body: nuevoPedido });
```

`api()` se encarga de:

1. Armar la URL hacia el **API Gateway**: `NEXT_PUBLIC_API_URL` + la ruta.
2. Agregar el encabezado **`Authorization: Bearer <token>`** si hay sesión.
3. Enviar el cuerpo como JSON y convertir la respuesta.
4. Traducir los errores a mensajes legibles:

| Respuesta | Qué hace el frontend |
|---|---|
| Sin conexión | "No se pudo conectar con el servidor. Revisa que el API Gateway (puerto 9090)…" |
| `401` | Cierra la sesión: "Tu sesión expiró. Inicia sesión nuevamente." |
| `403` | "No tienes permisos para realizar esta acción." |
| Otro error | Muestra el mensaje que envía el microservicio |

### Endpoints que usa cada página

Todas las rutas usan el prefijo versionado **`/api/v1`**.

| Página | Endpoints | Acceso |
|---|---|---|
| `/login` | `POST /auth/login` | Público |
| `/registro` | `POST /auth/registrar`, `POST /auth/login`, `POST /clientes` | Público |
| `/` (inicio) | `GET /productos/categorias` | Público |
| `/productos` | `GET /productos`, `GET /productos/categorias` | Público |
| `/carrito` | `GET /clientes/buscar?mail=`, `POST /clientes`, `POST /pedidos` | Cliente |
| `/vendedor` | `GET /productos`, `GET /pedidos` | Vendedor |
| `/admin` | `GET/POST/PUT/DELETE /productos`, `GET /productos/medidas`, `GET/PUT/DELETE /pedidos`, `GET /clientes`, `GET /admin/usuarios` | Administrador |

```
Navegador (React)  ──fetch + JWT──▶  API Gateway :9090  ──▶  Microservicio  ──▶  MySQL
                                     valida el token          Spring Security
                                                              revisa el rol
```

---

## 🔐 Autenticación y roles

### Inicio de sesión

1. El usuario ingresa su **correo** y contraseña.
2. `POST /api/v1/auth/login` devuelve un **token JWT** con el usuario (`sub`), su `correo` y sus `roles`.
3. El token se guarda en `localStorage` (`becs_token`).
4. Según el rol, se redirige a `/admin`, `/vendedor` o `/productos`.

El registro siempre crea usuarios con rol **CLIENTE**: el backend ignora cualquier rol que se envíe.

### Roles

| Rol en el backend | Vista | Página de inicio |
|---|---|---|
| `ADMIN` / `OWNER` | Administrador | `/admin` |
| `STAFF` | Vendedor | `/vendedor` |
| `CLIENTE` | Cliente | `/productos` |

- **`Navegacion.tsx`** muestra en el menú solo las opciones del rol. Al vendedor no le aparecen la tienda ni el carrito.
- **`RutaProtegida.tsx`** redirige si alguien entra a una ruta que no le corresponde: sin sesión → `/login`; otro rol → su página de inicio.
- La sesión se lee con el hook **`useSesion()`** (basado en `useSyncExternalStore`) para evitar errores de hidratación, porque `localStorage` no existe en el servidor.

> 🔒 El frontend solo **oculta** lo que el rol no puede usar. La seguridad real la aplica el backend: el Gateway valida el JWT y cada microservicio revisa el rol con Spring Security, aunque alguien llame a la API directamente.

---

## 🖥 Páginas

### Inicio (`/`)
Presentación de la tienda y categorías **cargadas desde la base de datos**. Cada tarjeta lleva a `/productos?categoria=<nombre>`.

### Productos (`/productos`)
Catálogo desde `GET /productos`, con buscador, filtro por categoría y botón para agregar al carrito. Si la URL trae una categoría que no existe, se muestran todos los productos.

### Carrito (`/carrito`)
El carrito se guarda en `localStorage`. Al confirmar la compra (requiere sesión de cliente):
1. Busca la ficha del cliente por su correo o la crea si es su primera compra.
2. Pide la fecha de retiro y una observación opcional.
3. Registra **un pedido por producto** con `POST /pedidos`.
4. Si algún producto falla, solo ese queda en el carrito para reintentarlo.

### Registro (`/registro`)
Crea la cuenta (`/auth/registrar`), inicia sesión automáticamente y crea la ficha del cliente con su dirección (`/clientes`). El correo es el nombre de usuario.

### Panel del vendedor (`/vendedor`)
Pestañas de **Pedidos** y **Productos** con el botón **Ver**, que abre el detalle en una ventana modal. No tiene opciones para crear, editar ni eliminar.

### Panel del administrador (`/admin`)
| Pestaña | Acciones |
|---|---|
| Productos | Ver, crear, editar y eliminar (con categorías y unidades de medida desde la BD) |
| Pedidos | Ver, marcar entregado o pendiente, eliminar |
| Clientes | Listado completo |
| Usuarios | Listado con sus roles |

---

## 🧪 Pruebas

### Pruebas unitarias (QUnit)
Con `npm run dev` corriendo, abrir **http://localhost:3000/tests**. Prueban las funciones de `app/validadoresBecs.js`:

| Función | Regla |
|---|---|
| `validarNombre` | Mínimo 3 caracteres |
| `validarPass` | Mínimo 6 caracteres (el mismo mínimo del backend) |
| `validarConfirmacion` | Las contraseñas coinciden |
| `validarMail` | Formato de correo válido |
| `calcularTotalCarrito` | Suma de precio × cantidad |

### Prueba manual de los roles
1. Registrarse como cliente, agregar productos y confirmar un pedido.
2. Ingresar como vendedor: el pedido aparece en `/vendedor`, solo con el botón **Ver**.
3. Ingresar como administrador: marcar el pedido como entregado y crear o editar un producto.
4. Con sesión de vendedor, escribir `/admin` en la barra de direcciones: redirige a `/vendedor`.

> Para convertir un usuario en vendedor o administrador, cambiar su rol en la base `db_seguridad` (`UPDATE usuario_roles SET rol_id = 1 WHERE usuario_id = …` para STAFF o `rol_id = 3` para ADMIN) y volver a iniciar sesión.

### Documentación de la API
Swagger del backend: **http://localhost:9090/swagger-ui.html**.

---

## 🩺 Solución de problemas

| Síntoma | Causa probable | Solución |
|---|---|---|
| "No se pudo conectar con el servidor" | El Gateway o los microservicios no están levantados | Iniciar XAMPP, los microservicios y el API Gateway (9090) |
| Error de **CORS** en la consola (F12) | El Gateway no permite el origen `localhost:3000` | Agregar `http://localhost:3000` a `allowedOrigins` del Gateway y reiniciarlo |
| "Usuario o contraseña incorrectos" | El usuario no existe en `db_seguridad` | Registrarse en `/registro` o usar un usuario de prueba del backend |
| `Unknown database 'db_seguridad'` al levantar auth | La base no está importada | Crear `db_seguridad` en phpMyAdmin e importar `db_seguridad.sql` |
| "Tu sesión expiró" | El token JWT venció (2 horas) | Iniciar sesión nuevamente |
| La página de productos sale vacía | Catálogo sin datos o servicio caído | Revisar `http://localhost:9090/api/v1/productos` en el navegador |
| Cambios en `.env.local` no se aplican | Next.js lee las variables al iniciar | Detener y volver a ejecutar `npm run dev` |
| El puerto 3000 está ocupado | Otra aplicación lo usa | `npm run dev -- -p 3001` y agregar ese origen al CORS del Gateway |

---

## 📌 Versión anterior

Los archivos `index.html`, `productos.html`, `registro.html` y `estilo.css` de la raíz corresponden a la **Evaluación 1** (HTML, CSS y JavaScript sin framework). Se conservan como referencia; la versión actual es la aplicación de la carpeta `becs/`.
