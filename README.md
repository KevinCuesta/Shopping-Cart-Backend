# Backend - Shopping Cart

## Descripcion general

Este proyecto es el backend del carrito de compras, construido con Node.js y Express. Su objetivo es proporcionar una API robusta para gestionar productos, categorias y ordenes, con integracion directa a una base de datos PostgreSQL.

## Que incluye

- API REST para la gestion de productos y categorias
- Procesamiento de ordenes de compra (checkout)
- Conexion segura a base de datos PostgreSQL
- Manejo de errores y validaciones
- Configuracion de CORS para integracion con frontend

## Estructura principal

### `server.js`
Es el archivo principal del servidor.
- Configura el servidor Express
- Establece la conexion a la base de datos
- Define los endpoints de la API
- Maneja el procesamiento de checkout

## Como ejecutar

1. Abre una terminal en la carpeta del proyecto:
2. Instala dependencias si no lo has hecho:
   `npm install`
3. Inicia el servidor:
   `npm run dev` (para desarrollo) o `npm start` (para produccion)

## Repositorios relacionados

- Base de datos: https://github.com/KevinCuesta/Shopping-Cart-Bd/tree/dev
- Frontend: https://github.com/KevinCuesta/Shopping-Cart-Frontend/tree/dev
- Backend: https://github.com/KevinCuesta/Shopping-Cart-Backend/tree/dev
