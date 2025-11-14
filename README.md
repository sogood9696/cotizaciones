# Oferta Regional

Panel administrativo modular para cotizaciones regionales con un backend propio (Express + Prisma) y un frontend en Vite + React.

## Arquitectura

```
frontend/  → Vite + React + Tailwind + shadcn/ui
backend/   → Express + Prisma + SQLite/Postgres
uploads/   → Archivos importados, PDFs y adjuntos
```

Todo el frontend consume el backend mediante la variable `VITE_API_BASE_URL`. Supabase fue removido completamente.

## Requisitos

- Node.js 20+
- npm 10+
- SQLite (dev) / Postgres (prod)

## Variables de entorno

### Frontend (`.env`)
```bash
VITE_API_BASE_URL=http://localhost:3000/api
```

### Backend (`backend/.env`)
```bash
DATABASE_URL="file:./dev.db"
UPLOADS_DIR="./uploads/planeacion-imports"
PORT=3000
JWT_SECRET="cambia-esto"
DEFAULT_ADMIN_EMAIL=admin@cotizaciones.com
DEFAULT_ADMIN_PASSWORD=admin123
DEFAULT_ADMIN_NAME=Administrador
```
> Para producción edita `backend/prisma/schema.prisma` y cambia `provider = "sqlite"` por `provider = "postgresql"`, luego apunta `DATABASE_URL` al connection string de tu base y ejecuta `npx prisma migrate deploy`.

## Instalación

```bash
# Backend
cd backend
npm install
cp .env.example .env
npx prisma migrate dev
npm run dev        # http://localhost:3000

# Frontend
cd ../
npm install
npm run dev        # http://localhost:5173
```

Scripts adicionales:
```bash
# Backend
npm run build          # compila TypeScript → dist
npm run start          # ejecuta dist/server.js
npm run migrate        # prisma migrate dev
npm run deploy:migrate # prisma migrate deploy (producción)

# Frontend
npm run build
npm run preview
npm run lint
```

## Bloque 1 – Catálogos y precios ✅

- **Proveedores**: CRUD completo con estado/ciudad/contacto y toggle de activo.
- **Productos**: CRUD con SKU, unidad, proveedor asociado y precio base.
- **HistorialPrecioProveedor**: registro de precios con `lead time`, consulta de los últimos 3 movimientos y captura directa desde la UI.
- **Frontend**: las páginas de Productos y Proveedores consumen los nuevos endpoints y muestran dashboards limpios con tarjetas, tablas y formularios shadcn.
- **Login de desarrollo**: el backend se inicializa con el usuario `admin@cotizaciones.com` / `admin123` (configurable en `.env`).

### Endpoints relevantes

| Método | Ruta                                   | Descripción                              |
|--------|----------------------------------------|------------------------------------------|
| GET    | `/api/catalog/providers`               | Lista de proveedores                      |
| POST   | `/api/catalog/providers`               | Crea proveedor                            |
| PUT    | `/api/catalog/providers/:id`           | Actualiza proveedor                       |
| DELETE | `/api/catalog/providers/:id`           | Elimina proveedor                         |
| GET    | `/api/catalog/products`                | Lista productos (con proveedor y último precio) |
| POST   | `/api/catalog/products`                | Crea producto                             |
| PUT    | `/api/catalog/products/:id`            | Actualiza producto                        |
| DELETE | `/api/catalog/products/:id`            | Elimina producto                          |
| GET    | `/api/catalog/products/:id/prices`     | Últimos precios (default 3)               |
| POST   | `/api/catalog/products/:id/prices`     | Registra nuevo precio                     |

Los datos se persisten vía Prisma en las tablas `Provider`, `Product` y `PriceHistory`.

## Planeación (vigente)

- `POST /api/import/upload` → guarda el Excel en `UPLOADS_DIR`, detecta columnas y devuelve preview.
- `POST /api/import/confirm` → normaliza datos (sin acentos, equivalencias, fuzzy 0.85) y llena `ImportItem`.
- `GET /api/planning/group` → agrupa por Estado/Ciudad con estatus (`ok`, `warning`, `error`).
- `POST /api/planning/prequote/:groupId` → genera cotización BORRADOR.
- `GET /api/planning/calendar` → alimenta la vista calendario.

El frontend ofrece tres pantallas: Importar archivo, Grupos (dashboard de tarjetas) y Calendario (react-big-calendar).

## Próximos bloques

1. **Catálogos y precios** ✅
2. Cotizaciones CRUD + PDFs (cliente/packing) con SKU/Nombres bloqueados
3. Clientes + contactos (búsqueda/autocomplete por región/pueblo)
4. Autenticación/Autorización avanzada (JWT + roles Cotizador/Master/Admin)
5. Deploy y Docker (Postgres + imágenes listas para producción)

Mientras migramos los módulos restantes, los menús que dependían de Supabase siguen mostrando datos vacíos mediante un stub. Cada bloque irá sustituyéndolos por llamadas reales al backend.
