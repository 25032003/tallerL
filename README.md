# Taller UMG – Laravel API + Vue 3 

Proyecto full-stack con backend en Laravel (API REST) y frontend en Vue 3 + Vite.

## Estructura
- `laravel-api/`: API en Laravel (usuarios y tareas)
- `vuejs-taller-umg/`: Frontend en Vue 3 + Vuetify

## Requisitos
- PHP 8.x, Composer
- Node.js 18+ (o compatible)
- MySQL/MariaDB (o el motor configurado en Laravel)

## Backend (Laravel)
1. Copiar/crear `.env` y configurar la base de datos.
2. Instalar dependencias y migrar:
   - `composer install`
   - `php artisan migrate`
3. Iniciar servidor:
   - `php artisan serve` (por defecto http://127.0.0.1:8000)

Endpoints principales:
- Usuarios
  - `GET  /api/usuarios/listUsers` – Listado de usuarios
  - `POST /api/usuarios/addUser` – Crear usuario
- Tareas
  - `GET  /api/tareas` – Listado con usuario asignado
  - `POST /api/tareas` – Crear tarea asignada a un usuario
  - `GET  /api/tareas/export/pendientes` – Exportar tareas pendientes a CSV (sin librerías externas)

## Frontend (Vue)
1. Crear `.env` con la URL del API si es distinta a la predeterminada:
   - `VITE_API_URL=http://127.0.0.1:8000/api`
2. Instalar e iniciar:
   - `npm install`
   - `npm run dev`

Rutas UI:
- `/usuarios` – Lista de usuarios (incluye fecha de creación)
- `/usuarios/nuevo` – Formulario para crear usuario (botón “Agregar usuario”)
- `/tareas` – Crear y listar tareas + botón de descarga CSV (“DESCARGAR FORMULARIO”)

## Funcionalidades implementadas
- Botón “Agregar usuario” funcional desde el frontend (consume `POST /api/usuarios/addUser`).
- Tabla de usuarios muestra la fecha de creación (`created_at`).
- Módulo de tareas: migración, modelo, controlador y endpoints.
- Exportación de reporte en CSV de tareas pendientes sin librerías externas.

## Notas
- El frontend agrega el token Bearer automáticamente excepto para `/login` y `/register`.
- Ajusta CORS en `laravel-api/config/cors.php` si accedes desde otro origen.
