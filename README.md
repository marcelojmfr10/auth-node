# 08-user-store

API de tienda: autenticación con validación por correo, categorías, productos y subida de imágenes.

## Stack

- Express 4.18.2
- TypeScript 5.2.2
- Mongoose 8.14.0
- JWT 9.0.2

## Arquitectura

- Express: routes → controller → service → modelo Mongoose.
- JWT con middleware `validateJWT`.

### Estructura

| Ruta | Contenido |
|---|---|
| `src/presentation/` | auth, category, products, file-upload, images, middlewares, services |
| `src/domain/` | DTOs, entidades, errores |
| `src/data/` | Modelos Mongoose y seed |
| `src/config/` | Adaptadores bcrypt, jwt, uuid; env |

## Puesta en marcha

```bash
npm install
cp .env.template .env   # completar valores
npm run dev
```

### Variables de entorno

Definidas a partir de `.env.template`:

- `MONGO_URL`
- `MONGO_DB_NAME`
- `PORT`
- `JWT_SEED`
- `SEND_EMAIL`
- `MAILER_SERVICE`
- `MAILER_EMAIL`
- `MAILER_SECRET_KEY`
- `WEBSERVICE_URL`

## Scripts

| Comando | Ejecuta |
|---|---|
| `npm run dev` | `tsnd --respawn --clear src/app.ts` |
| `npm run build` | `rimraf ./dist && tsc` |
| `npm start` | `npm run build && node dist/app.js` |
| `npm run seed` | `ts-node-dev ./src/data/seed/seed.ts` |
