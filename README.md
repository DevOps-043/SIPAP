# SIPAP

Sistema Integral de Gestion para Papeleria construido con Electron, React, TypeScript y MySQL.

## Requisitos

- Node.js 22 o superior.
- MySQL 8 o superior instalado localmente.
- En PowerShell usa `npm.cmd`, porque `npm.ps1` puede estar bloqueado por ExecutionPolicy.

## Configuracion inicial

1. Copia `.env.example` a `.env` y ajusta las credenciales de MySQL.
2. Crea la base de datos y tablas:

   ```bash
   mysql -u root -p < database/schema.sql
   ```

3. Genera el hash de la contrasena inicial si quieres cambiar el valor por defecto:

   ```bash
   npm.cmd run db:hash -- admin123
   ```

4. Aplica `database/seed.sql`.
5. Instala dependencias y ejecuta:

   ```bash
   npm.cmd install
   npm.cmd run dev
   ```

Usuario inicial sugerido: `admin`. Contrasena: `admin123`.
