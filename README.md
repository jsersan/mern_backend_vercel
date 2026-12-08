# MERN Backend (Vercel)

API REST de la aplicación MERN para **administrar proyectos**. Gestiona el registro y la autenticación de usuarios (email y password, o cuenta de Google) y está preparada para desplegarse en [Vercel](https://vercel.com).

El frontend de esta aplicación está en [jsersan/mern_frontend](https://github.com/jsersan/mern_frontend).

## Tecnologías

- Node.js y Express
- MongoDB (Atlas) con Mongoose
- Autenticación con JWT
- Login con Google mediante `google-auth-library`
- CORS con lista blanca de orígenes
- Envío de emails para confirmar la cuenta y recuperar el password

## Estructura

```
├── controllers/   Lógica de cada ruta (usuarioController.js, ...)
├── helpers/       generarJWT, generarId, envío de emails
├── middleware/    checkAuth.js (protege rutas con JWT)
├── models/        Modelos de Mongoose (Usuario, ...)
├── routes/        Definición de rutas
├── index.js       Punto de entrada de la aplicación
└── .env           Variables de entorno (no se sube a Git)
```

## Instalación en local

```bash
git clone https://github.com/jsersan/mern_back_vercel.git
cd mern_back_vercel
npm install
```

Crea un archivo `.env` en la raíz (ver la sección siguiente) y arranca el servidor:

```bash
node index.js
```

El servidor queda escuchando en `http://localhost:4000`.

## Variables de entorno

Ejemplo de `.env`:

```env
PORT=4000
MONGO_URI=mongodb+srv://usuario:password@cluster.mongodb.net/nombre-bd
JWT_SECRET=una_clave_larga_y_aleatoria
FRONTEND_URL=http://localhost:3000
GOOGLE_CLIENT_ID=tu_client_id.apps.googleusercontent.com

# Envío de emails
EMAIL_HOST=
EMAIL_PORT=
EMAIL_USER=
EMAIL_PASS=
```

| Variable | Descripción |
|---|---|
| `PORT` | Puerto en local (4000 por defecto en desarrollo) |
| `MONGO_URI` | Cadena de conexión a MongoDB Atlas |
| `JWT_SECRET` | Clave con la que se firman y verifican los tokens |
| `FRONTEND_URL` | URL del frontend permitida por CORS |
| `GOOGLE_CLIENT_ID` | ID de cliente OAuth de Google. Debe ser **exactamente el mismo** que usa el frontend |
| `EMAIL_*` | Credenciales del servicio de correo |

> **Importante:** el archivo `.env` no debe subirse nunca al repositorio. Está incluido en `.gitignore`.

## Endpoints de usuarios

Ruta base: `/api/usuarios`

| Método | Ruta | Acceso | Descripción |
|---|---|---|---|
| POST | `/` | Público | Registra un usuario y envía el email de confirmación |
| POST | `/login` | Público | Inicia sesión con email y password |
| POST | `/google` | Público | Inicia sesión con una cuenta de Google |
| GET | `/confirmar/:token` | Público | Confirma la cuenta |
| POST | `/olvide-password` | Público | Envía el email para recuperar el password |
| GET | `/olvide-password/:token` | Público | Comprueba que el token de recuperación es válido |
| POST | `/olvide-password/:token` | Público | Guarda el nuevo password |
| GET | `/perfil` | Privado | Devuelve los datos del usuario autenticado |

Las rutas privadas requieren la cabecera:

```
Authorization: Bearer <token>
```

El resto de rutas de la aplicación (proyectos, tareas, etc.) están en la carpeta `routes/`.

## Login con Google

El frontend obtiene un token de Google (Google Identity Services) y lo envía al backend:

```http
POST /api/usuarios/google
Content-Type: application/json

{ "credential": "<token de Google>" }
```

El backend:

1. Verifica el token con `google-auth-library` y comprueba que el email está verificado por Google.
2. Si el usuario no existe, lo crea ya confirmado, con un password aleatorio.
3. Si existe pero no estaba confirmado, lo confirma.
4. Devuelve `_id`, `nombre`, `email` y un JWT propio, igual que el login normal.

Para que funcione hay que crear un **ID de cliente OAuth de tipo "Aplicación web"** en Google Cloud y añadir en *Orígenes autorizados de JavaScript* las URLs del frontend (por ejemplo `http://localhost:3000` y la URL de producción).

## Despliegue en Vercel

Vercel detecta aplicaciones Express sin configuración si el archivo de entrada (`index.js`, `app.js` o `server.js`) está en la raíz del proyecto o en `src/`.

1. Sube el repositorio a GitHub.
2. En Vercel: **Add New → Project** e importa este repositorio.
3. En **Environment Variables** añade todas las variables del `.env`.
4. Despliega.

Después del primer despliegue:

- Pon en `FRONTEND_URL` la URL del frontend en producción, exacta y sin barra final, y comprueba que está en la lista blanca de CORS de `index.js`.
- En MongoDB Atlas, en **Network Access**, permite el acceso desde Vercel. Sus funciones no tienen IP fija, por lo que se suele permitir `0.0.0.0/0`. Usa un usuario y una contraseña de base de datos fuertes.
- En el frontend, apunta `VITE_BACKEND_URL` a la URL de este backend y vuelve a desplegarlo.

> En Vercel la aplicación se ejecuta como función serverless, no como un servidor siempre encendido. No se puede depender de estado guardado en memoria entre peticiones.

## Seguridad

- No subas `.env` al repositorio. Si alguna vez se subió, cambia todas las claves (base de datos, JWT, correo).
- Usa un `JWT_SECRET` largo y aleatorio.
- El token de Google siempre se verifica en el servidor; nunca se confía en el email que envíe el cliente.

## Licencia

Proyecto educativo.
