# POS80 - Sistema de Punto de Venta

Este es un sistema de punto de venta moderno construido con Laravel y Livewire, diseñado para ofrecer una experiencia de usuario fluida y eficiente.

## 🚀 Tecnologías Principales

- **PHP 8.2+**
- **Laravel 12.0**
- **Livewire con Volt y Flux**
- **TailwindCSS 4.0**
- **MySQL 8.0**
- **Docker** (usando Laravel Sail)

## 📋 Requisitos Previos

- Docker y Docker Compose
- Composer
- Node.js y npm

## 🛠️ Instalación

1. Clonar el repositorio:
```bash
git clone [url-del-repositorio]
cd pos80
```

2. Instalar dependencias de PHP:
```bash
composer install
```

3. Instalar dependencias de Node.js:
```bash
npm install
```

4. Configurar el entorno:
```bash
cp .env.example .env
```

5. Iniciar los contenedores Docker:
```bash
./vendor/bin/sail up -d
```

6. Generar la clave de la aplicación:
```bash
./vendor/bin/sail artisan key:generate
```

7. Ejecutar las migraciones:
```bash
./vendor/bin/sail artisan migrate
```

## 🚀 Desarrollo

Para iniciar el entorno de desarrollo:

```bash
composer dev
```

Este comando iniciará:
- Servidor Laravel
- Cola de trabajos
- Logs en tiempo real
- Vite para el frontend

## 🧪 Pruebas

El proyecto utiliza Pest PHP para las pruebas. Para ejecutar las pruebas:

```bash
composer test
```

## 📦 Estructura del Proyecto

- `/app` - Lógica principal de la aplicación
  - `/Http/Controllers` - Controladores de la aplicación
  - `/Livewire` - Componentes Livewire
  - `/Models` - Modelos Eloquent
- `/resources`
  - `/views` - Vistas Blade y componentes
  - `/css` - Estilos CSS
  - `/js` - JavaScript
- `/routes` - Definición de rutas
- `/tests` - Pruebas automatizadas
- `/database` - Migraciones y seeders

## 🐳 Docker

El proyecto utiliza Laravel Sail para la configuración de Docker, incluyendo:
- Servidor web con PHP 8.2
- MySQL 8.0
- Soporte para Vite

## 🔐 Autenticación

El sistema incluye un sistema de autenticación completo con:
- Registro de usuarios
- Inicio de sesión
- Recuperación de contraseña
- Verificación de correo electrónico
- Gestión de perfil

## 🤝 Contribución

Las contribuciones son bienvenidas. Por favor, asegúrate de:

1. Crear una rama para tu feature
2. Seguir los estándares de codificación
3. Escribir pruebas para los nuevos features
4. Documentar los cambios realizados

## 📄 Licencia

Este proyecto está bajo la Licencia MIT.