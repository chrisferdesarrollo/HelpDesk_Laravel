# 🎫 HelpDesk - Sistema de Gestión de Tickets

Sistema de mesa de ayuda (HelpDesk) desarrollado con Laravel para gestionar tickets de soporte técnico, asignación de tareas y seguimiento de incidencias.

## 📋 Características

- ✅ Gestión completa de tickets de soporte
- 👥 Sistema de roles y permisos (Admin, Técnico, Cliente)
- 📊 Dashboard con estadísticas y métricas
- 🔔 Sistema de notificaciones
- 📝 Historial de acciones (logs)
- 🏷️ Categorías y prioridades personalizables
- 🔍 Búsqueda y filtrado avanzado
- 📎 Adjuntar archivos a los tickets
- 💬 Sistema de comentarios y respuestas
- 📧 Notificaciones por email

## 🛠️ Tecnologías

- **Backend:** Laravel 11.x
- **Frontend:** Laravel Breeze + Blade
- **Base de datos:** MySQL 8.0
- **Servidor local:** Laragon
- **Control de versiones:** Git

## 📦 Requisitos

- PHP >= 8.2
- Composer
- MySQL >= 8.0
- Node.js >= 18.x
- NPM o Yarn

## 🚀 Instalación

### 1. Clonar el repositorio

```bash
git clone https://github.com/tu-usuario/helpdesk.git
cd helpdesk
```

### 2. Instalar dependencias de PHP

```bash
composer install
```

### 3. Instalar dependencias de Node.js

```bash
npm install
```

### 4. Configurar variables de entorno

```bash
# Copiar archivo de ejemplo
cp .env.example .env

# Generar clave de aplicación
php artisan key:generate
```

### 5. Configurar base de datos

Edita el archivo `.env` con tus credenciales:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=helpdesk_laravel
DB_USERNAME=root
DB_PASSWORD=
```

### 6. Crear la base de datos

```sql
CREATE DATABASE helpdesk_laravel;
```

### 7. Ejecutar migraciones

```bash
php artisan migrate
```

### 8. Poblar base de datos (opcional)

```bash
php artisan db:seed
```

### 9. Compilar assets

```bash
# Desarrollo
npm run dev

# Producción
npm run build
```

### 10. Iniciar servidor de desarrollo

```bash
php artisan serve
```

Accede a: **http://127.0.0.1:8000**

## 📊 Estructura de la Base de Datos

### Tablas principales

- **users** - Usuarios del sistema
- **roles** - Roles (Admin, Técnico, Cliente)
- **tickets** - Tickets de soporte
- **categories** - Categorías de tickets
- **priorities** - Niveles de prioridad
- **statuses** - Estados de los tickets
- **comments** - Comentarios en los tickets
- **attachments** - Archivos adjuntos
- **logs** - Historial de acciones
- **notifications** - Notificaciones del sistema

## 👤 Usuarios de Prueba

Después de ejecutar los seeders:

| Rol | Email | Password |
|-----|-------|----------|
| Admin | admin@helpdesk.com | password |
| Técnico | tecnico@helpdesk.com | password |
| Cliente | cliente@helpdesk.com | password |

## 🎯 Uso

### Crear un ticket

1. Inicia sesión como cliente
2. Ve a "Nuevo Ticket"
3. Completa el formulario
4. Adjunta archivos si es necesario
5. Envía el ticket

### Gestionar tickets (Técnico/Admin)

1. Inicia sesión
2. Ve al dashboard
3. Visualiza tickets pendientes
4. Asigna, actualiza estado o responde
5. Cierra el ticket cuando esté resuelto

## 📁 Estructura del Proyecto

```
helpdesk/
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   └── Middleware/
│   ├── Models/
│   └── Services/
├── database/
│   ├── migrations/
│   ├── seeders/
│   └── factories/
├── resources/
│   ├── views/
│   ├── css/
│   └── js/
├── routes/
│   ├── web.php
│   └── api.php
└── public/
```

## 🔧 Comandos Útiles

```bash
# Limpiar caché
php artisan cache:clear
php artisan config:clear
php artisan view:clear

# Refrescar base de datos
php artisan migrate:fresh --seed

# Crear nuevo controlador
php artisan make:controller NombreController

# Crear nuevo modelo con migración
php artisan make:model NombreModelo -m

# Ver rutas
php artisan route:list

# Ejecutar tests
php artisan test
```

## 🤝 Contribuir

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📝 Licencia

Este proyecto está bajo la licencia MIT. Ver el archivo [LICENSE](LICENSE) para más detalles.

## 👨‍💻 Autor

**Fernando Chrisostomo**
- GitHub: [@tu-usuario](https://github.com/tu-usuario)
- Email: ferch@example.com

## 🙏 Agradecimientos

- Laravel Framework
- Laragon
- Comunidad de desarrolladores

---

⭐ Si este proyecto te fue útil, considera darle una estrella en GitHub!
