# Blog API

Aplicación desarrollada con Laravel.

## Requisitos

Antes de descargar e instalar el proyecto, asegúrate de tener instalado:

- [Git](https://git-scm.com/downloads).
- PHP 8.3 o superior.
- [Composer](https://getcomposer.org/download/).
- [Node.js y npm](https://nodejs.org/), para compilar los recursos del frontend.

En Windows puedes comprobar las versiones desde PowerShell:

```powershell
php -v
composer -V
node -v
npm -v
```

## Descargar el proyecto

Clona el repositorio y entra en la carpeta del proyecto:

```powershell
git clone https://github.com/Gely88-arch/Desarrollo-de-backend-con-frameworks.git
cd Desarrollo-de-backend-con-frameworks\Tema 3\Blog-api\blog-api
```

También puedes descargar el repositorio como archivo ZIP desde GitHub, seleccionando
**Code > Download ZIP**. Después, descomprime el archivo y abre PowerShell en la
carpeta `blog-api`.

## Instalación

Ejecuta los siguientes comandos desde la carpeta del proyecto:

```powershell
composer install
Copy-Item .env.example .env
php artisan key:generate
php artisan migrate
npm install
npm run build
```

El proyecto utiliza SQLite por defecto. La base de datos se encuentra en
`database/database.sqlite`; no es necesario instalar MySQL para ejecutar esta
configuración.

## Ejecutar la aplicación

Inicia el servidor de desarrollo:

```powershell
php artisan serve
```

Abre [http://localhost:8000](http://localhost:8000) en el navegador.

Para trabajar con los recursos frontend en modo desarrollo, ejecuta `npm run dev`
en otra ventana de PowerShell.

## Pruebas

Para ejecutar las pruebas automatizadas:

```powershell
php artisan test
```

## Documentación de Laravel

- [Documentación oficial de Laravel](https://laravel.com/docs)
- [Documentación de Laravel sobre instalación](https://laravel.com/docs/installation)
