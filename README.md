# SunBlog

Aplicación web de blog construida sobre Laravel con panel de administración en Filament para gestionar publicaciones, categorías y contenido desde el navegador.

![Vista previa de SunBlog](https://github.com/user-attachments/assets/a8f5c256-e5ab-441f-8ef3-19a8ceb1d167)

[![PHP](https://img.shields.io/badge/PHP-8.2%2B-777BB4?style=flat-square)](https://www.php.net/)
[![Laravel](https://img.shields.io/badge/Laravel-12.x-FF2D20?style=flat-square)](https://laravel.com/)
[![Filament](https://img.shields.io/badge/Filament-Admin%20Panel-F59E0B?style=flat-square)](https://filamentphp.com/)
[![License](https://img.shields.io/badge/License-MIT-111827?style=flat-square)](LICENSE)

---

## Qué hace

SunBlog separa la lectura pública del mantenimiento editorial:

- **Lectura web**: Listado de artículos, vista de entrada y navegación por categorías.
- **Panel Filament**: Alta, edición, borrador/publicación y organización de contenido sin tocar SQL ni vistas manuales.
- **Base extensible**: Pensado para añadir etiquetas, autores, SEO o comentarios sin rehacer el núcleo.

## Requisitos y stack

| Capa | Herramienta | Uso práctico |
| :--- | :--- | :--- |
| Backend | PHP + Laravel | Rutas, controladores, modelos y autenticación |
| Admin | Filament | Formularios, tablas, filtros y recursos CRUD |
| Base de datos | MySQL / MariaDB o SQLite | Almacenamiento de entradas y taxonomías |
| Assets | Node.js + Vite | Compilación de estilos y scripts del frontend |

## Instalación local

```bash
git clone [https://github.com/TU_USUARIO/sunblog.git](https://github.com/TU_USUARIO/sunblog.git)
cd sunblog

composer install
cp .env.example
