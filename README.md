# Appunti — API

API REST de **Appunti**, una app de notas personales. Cada persona crea su cuenta, inicia sesión y administra sus notas: las crea, las edita, las marca como importantes y las borra.

La app móvil que la consume está en **[appunti-react-native](https://github.com/ignaciooocs/appunti-react-native)**.

> Proyecto de aprendizaje de 2022.

---

## Endpoints

| Método | Ruta | Requiere token | Qué hace |
|---|---|---|---|
| `POST` | `/api/users` | — | Registro. Valida los datos con express-validator y guarda la contraseña con bcrypt. |
| `POST` | `/api/login` | — | Inicio de sesión. Devuelve un JWT y los datos del usuario. |
| `GET` | `/api/users` | — | Lista de usuarios. |
| `GET` | `/api/users/:id` | Sí | Un usuario con sus notas. |
| `DELETE` | `/api/users/:id` | Sí | Borra la cuenta. |
| `GET` | `/api/notes` | — | Lista de notas. |
| `GET` | `/api/notes/:id` | Sí | Una nota. |
| `POST` | `/api/notes` | Sí | Crea una nota a nombre del usuario del token. |
| `PUT` | `/api/notes/:id` | Sí | Edita el contenido y la marca de importante. |
| `DELETE` | `/api/notes/:id` | Sí | Borra una nota. |

El token se envía en la cabecera `Authorization: Bearer <token>`.

En [`request/`](request/) hay un ejemplo de cada llamada para la extensión REST Client de VS Code.

---

## Stack

Node.js · Express · MongoDB con Mongoose · JWT (`jsonwebtoken`) · bcrypt · express-validator · Standard

---

## Cómo correrlo

**Requisitos:** Node 16+ y una base de datos MongoDB (local o Atlas).

```bash
npm install
npm run dev
```

### Variables de entorno

Crear un archivo `.env` en la raíz:

| Variable | Para qué |
|---|---|
| `PORT` | Puerto del servidor, por ejemplo `3001`. |
| `DATA_BASE_URI` | Cadena de conexión de MongoDB. |
| `SECRET` | Clave con la que se firman los JWT. |

---

## Estado

Se conserva como quedó en 2022. Limitaciones conocidas:

- Las rutas protegidas comprueban que el token sea válido, pero no que la nota o la cuenta pertenezcan a quien hace la petición.
- `GET /api/users` y `GET /api/notes` son públicas.
- Los tokens no expiran.
- No tiene tests.
