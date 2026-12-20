# Coffee Management API

NestJS starter for the coffee application. `src/app.module.ts` configures the TypeORM connection. The user model is in `src/user/entities/user.entity.ts`. The user controller is a placeholder.

## Local development

Point `DB_HOST`, `DB_PORT`, `DB_USERNAME`, `DB_PASSWORD` and `DB_NAME` at a local MySQL database. Schema synchronization is enabled, so use a disposable database.

```sh
npm ci
npm run start:dev
```

Run `npm run build` to check the production build locally.
