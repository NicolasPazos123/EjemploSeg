# EjemploSeg: autenticación y CRUD en Laravel

Materia: Lenguajes de Programación | Periodo: 2026-2 | Estado: Completado

## Capturas / Demo

![Flujo de una petición](docs/screenshots/main.svg)

> Diagrama del flujo MVC del proyecto

## Funcionalidad

- [x] Proyecto Laravel base con los modelos Persona, Interes y User. [Commit](https://github.com/NicolasPazos123/EjemploSeg/commit/f4d2ca85ecc5cfebedeae73ed426426039a1c4e0)
- [x] CRUD de personas e intereses con controladores de recurso. [Commit](https://github.com/NicolasPazos123/EjemploSeg/commit/00b2387dfbd5c3704b4d317f6439490e0b52649b)
- [x] Inicio de sesión, registro, dashboard y rutas protegidas con el middleware `auth`. [Commit](https://github.com/NicolasPazos123/EjemploSeg/commit/66b2f58a33e4d2ccdfb2ccf304a11107d79603b6)

## Tecnologías

`PHP` | `Laravel` | `Blade` | `SQLite` | `Vite`

## Ejecución

```bash
git clone https://github.com/NicolasPazos123/EjemploSeg.git
cd EjemploSeg
composer install
npm install
cp .env.example .env
php artisan key:generate
php artisan migrate
npm run build
php artisan serve
```

## Métricas de Progreso

| Indicador | Valor |
|---|---|
| Commits totales | 5 |
| Issues/PRs fusionados | 0/0 |
| Cobertura de pruebas | Sin medir (solo las pruebas de ejemplo de Laravel) |
| Última actualización | 2026-12-17 |

## Reflexión y Aprendizajes

- **Habilidades desarrolladas:** separar una aplicación web en modelo, vista y controlador, y proteger rutas para que solo un usuario autenticado las vea.
- **Qué funcionó bien:** `Route::resource` genera todas las rutas del CRUD de una vez y mantiene los controladores ordenados.
- **Qué se podría mejorar:** los mensajes de commit deberían ser cortos y describir el cambio (por ejemplo `feat: agrega login`) en lugar de la fecha; también faltan pruebas propias.
- **Conceptos clave aplicados de la materia:** patrón MVC, enrutamiento, middleware, ORM (Eloquent) y plantillas Blade.
