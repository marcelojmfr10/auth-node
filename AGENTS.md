# AGENTS.md — 08-user-store

API de tienda: autenticación con validación por correo, categorías, productos y subida de imágenes.

## Stack

- Express 4.18.2
- TypeScript 5.2.2
- Mongoose 8.14.0
- JWT 9.0.2

## Comandos

Gestor de paquetes: `npm`.

| Comando | Ejecuta |
|---|---|
| `npm run dev` | `tsnd --respawn --clear src/app.ts` |
| `npm run build` | `rimraf ./dist && tsc` |
| `npm start` | `npm run build && node dist/app.js` |
| `npm run seed` | `ts-node-dev ./src/data/seed/seed.ts` |

## Estructura

| Ruta | Contenido |
|---|---|
| `src/presentation/` | auth, category, products, file-upload, images, middlewares, services |
| `src/domain/` | DTOs, entidades, errores |
| `src/data/` | Modelos Mongoose y seed |
| `src/config/` | Adaptadores bcrypt, jwt, uuid; env |

## Arquitectura

- Express: routes → controller → service → modelo Mongoose.
- JWT con middleware `validateJWT`.

## Convenciones

- Validación en DTOs estáticos; errores con `CustomError`.

## Precauciones

- Variables de entorno: `MONGO_URL`, `MONGO_DB_NAME`, `PORT`, `JWT_SEED`, `SEND_EMAIL`, `MAILER_SERVICE`, `MAILER_EMAIL`, `MAILER_SECRET_KEY`, `WEBSERVICE_URL`. No versionar valores reales.

Más detalle en [README.md](./README.md).
