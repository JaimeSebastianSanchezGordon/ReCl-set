# Estructura del Proyecto (Laravel)

Este documento explica para que sirve cada carpeta y como se organiza el codigo en este proyecto.

## Carpetas principales

- `app/` - Codigo principal de la aplicacion.
  - `Http/Controllers/` - Controladores (reciben requests y devuelven respuestas).
  - `Http/Requests/` - Validacion y reglas de formularios.
  - `Models/` - Modelos Eloquent (tablas y relaciones).
  - `Events/` - Eventos del dominio (ej. mensajes en tiempo real).
  - `Providers/` - Registro de servicios y configuracion interna.
- `bootstrap/` - Arranque del framework.
- `config/` - Configuracion (database, cache, session, etc.).
- `database/` - Migraciones, seeders y factories.
- `public/` - Entrada publica (index.php) y assets publicados.
- `resources/` - Vistas Blade, CSS y JS del frontend.
- `routes/` - Definicion de rutas web, API, consola y canales.
- `storage/` - Logs, cache, sesiones y vistas compiladas.
- `tests/` - Pruebas unitarias y de integracion.
- `vendor/` - Dependencias instaladas por Composer.

## Flujo basico de una solicitud

1. El navegador hace una solicitud HTTP.
2. Las rutas se definen en `routes/` y apuntan a un controlador.
3. El controlador ejecuta logica de negocio y consulta modelos Eloquent.
4. Los modelos representan tablas de la base de datos y usan migraciones.
5. El controlador devuelve una vista Blade o una respuesta JSON.

## Archivos clave

- `routes/index.php` - Rutas web principales.
- `resources/views/` - Plantillas Blade.
- `config/database.php` - Configuracion de base de datos.
- `.env` - Variables de entorno (credenciales y opciones locales).
- `database/migrations/` - Historial de cambios a la base de datos.

## Mapeo MVC (Modelos, Vistas, Controladores)

- Modelo (M)
  - `app/Models/` - Modelos Eloquent.
  - `database/migrations/` - Estructura de tablas.
  - `database/seeders/` y `database/factories/` - Datos de prueba y factories.
- Vista (V)
  - `resources/views/` - Plantillas Blade.
  - `resources/css/` y `resources/js/` - Assets del frontend.
- Controlador (C)
  - `app/Http/Controllers/` - Controladores HTTP.
  - `app/Http/Requests/` - Validacion de requests.
  - `routes/` - Rutas que conectan URL -> controlador.

## Arquitectura del proyecto

Este proyecto usa una arquitectura monolitica con patron MVC (Model-View-Controller). Las rutas y controladores viven en el backend de Laravel y las vistas Blade forman la capa de presentacion dentro del mismo proyecto.

## Autenticacion y cifrado (detalle)

- Guard y proveedor: `session` + Eloquent, definidos en [config/auth.php](config/auth.php#L14-L64).
- Controlador principal: [app/Http/Controllers/AuthController.php](app/Http/Controllers/AuthController.php#L14-L180) maneja registro, login, logout y recuperacion.
- Rutas: en [routes/index.php](routes/index.php#L18-L32), separadas por `guest` y `auth`.
- Hash de contrasenas: el modelo `User` usa el cast `password => hashed` en [app/Models/User.php](app/Models/User.php#L32-L41).
- Libreria/algoritmo: Laravel usa su sistema de hashing (HashManager). Por defecto el driver es `bcrypt` (internamente `password_hash()` de PHP con `PASSWORD_BCRYPT`) cuando no hay configuracion personalizada. En este proyecto no existe [config/hashing.php], por lo que se aplica el default del framework.
- Tokens de recuperacion: se guardan en `password_reset_tokens` segun [config/auth.php](config/auth.php#L86-L104).
- Cifrado de cookies/sesion: depende de `APP_KEY` en `.env` (clave para el encriptador de Laravel).
