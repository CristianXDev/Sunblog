# SunBlog

Aplicación web de blog construida sobre Laravel con panel de administración en Filament para gestionar publicaciones, categorías, comentarios y perfil de usuario desde el navegador.

![Vista previa de SunBlog](https://github.com/user-attachments/assets/a8f5c256-e5ab-441f-8ef3-19a8ceb1d167)

[![PHP](https://img.shields.io/badge/PHP-8.1%2B-777BB4?style=flat-square)](https://www.php.net/)
[![Laravel](https://img.shields.io/badge/Laravel-10.x-FF2D20?style=flat-square)](https://laravel.com/)
[![Filament](https://img.shields.io/badge/Filament-3.3-F59E0B?style=flat-square)](https://filamentphp.com/)
[![Livewire](https://img.shields.io/badge/Livewire-3.6-FB70A9?style=flat-square)](https://livewire.laravel.com/)
[![License](https://img.shields.io/badge/License-MIT-111827?style=flat-square)](LICENSE)

---

## ¿Qué hace?

SunBlog separa la lectura pública del mantenimiento editorial:

- **Lectura web**: Página principal (`/`), listado de artículos (`/blog`) y vista de entrada individual (`/post/{id}`).
- **Comentarios interactivos**: Componente de comentarios con Livewire (`App\Livewire\Comments`).
- **Panel Filament (`/dashboard`)**: Inicio de sesión, alta, edición y organización de publicaciones y categorías, además de vista interna de artículos (`/dashboard/view-post/{id}`).
- **Perfil de usuario**: Gestión de perfil y subida de avatar desde el panel mediante `filament-edit-profile` (`/dashboard/profile`).
- **Base extensible**: Arquitectura Laravel estándar lista para ampliar con etiquetas, SEO o roles sin rehacer el núcleo.

## Requisitos y stack

| Capa | Herramienta | Uso práctico |
| :--- | :--- | :--- |
| Backend | PHP 8.1+ y Laravel 10 | Rutas, controladores, modelos Eloquent y autenticación |
| Admin | Filament 3.3 | Formularios, tablas, filtros y recursos CRUD (`PostResource`, `CategoryResource`) |
| Interactividad | Livewire 3.6 | Comentarios dinámicos en las publicaciones |
| Plugins Filament | `filament-edit-profile`, `filament-emoji-picker` | Edición de perfil con avatar y selector de emojis |
| Base de datos | MySQL / MariaDB (configuración por defecto) | Almacenamiento de usuarios, categorías, entradas y comentarios |
| Assets | Node.js + Vite 5 | Compilación de estilos y scripts del frontend |

## Instalación local

```bash
git clone https://github.com/CristianXDev/sunblog.git
cd sunblog

composer install
cp .env.example .env
php artisan key:generate
```

Configura las credenciales de base de datos en `.env` (por defecto `DB_CONNECTION=mysql` en `127.0.0.1:3306`):

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=sunblog
DB_USERNAME=root
DB_PASSWORD=
```

Ejecuta las migraciones, enlaza el almacenamiento público (para avatares e imágenes) y compila los assets:

```bash
php artisan migrate
php artisan storage:link

npm install
npm run build
```

Crea un usuario administrador para acceder al panel de Filament:

```bash
php artisan make:filament-user
```

Inicia el servidor local:

```bash
php artisan serve
```

> En Windows también puedes iniciar el servidor usando el script incluido `comenzar.bat`.

## Rutas principales

| Ruta | Descripción |
| :--- | :--- |
| `/` | Página principal del sitio (`home.index`) |
| `/blog` | Listado público de artículos (`HomeController@blog`) |
| `/post/{id}` | Vista de artículo individual con comentarios (`HomeController@post`) |
| `/dashboard` | Panel de administración de Filament (requiere inicio de sesión) |
| `/dashboard/profile` | Configuración de perfil y avatar del usuario |
| `/dashboard/view-post/{id}` | Vista de publicación dentro del panel Filament |

## Estructura destacada

```text
app/
├── Filament/
│   ├── Pages/          # Dashboard, Blog y ViewPost
│   └── Resources/      # PostResource y CategoryResource
├── Http/Controllers/   # HomeController (blog y vista de post)
├── Livewire/           # Comments
├── Models/             # User, Category, Post y Comment
└── Providers/Filament/ # DashboardPanelProvider
database/migrations/    # Tablas users, categories, posts, comments y campos de perfil
routes/web.php          # Rutas públicas y vista interna de post
```

## Licencia

Distribuido bajo la licencia [MIT](LICENSE).
