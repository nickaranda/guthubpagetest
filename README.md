# ALFARAN — Tienda + Panel de administración (React + Express)
Av. San Martín 2335, Barranqueras, Chaco · WhatsApp 3625-537032

## Estructura
- `server/` API Express + SQLite (puerto 4000)
- `client/` Tienda React (puerto 5173)
- `admin/`  Panel de administración React, **aplicación separada** (puerto 5174)

## Puesta en marcha
    npm run install:all
    cp server/.env.example server/.env     # JWT_SECRET, ADMIN_EMAIL, ADMIN_PASSWORD, SMTP, MP_ACCESS_TOKEN
    npm run dev
Abrí http://localhost:5173 (tienda) y http://localhost:5174 (panel; ingresá con ADMIN_EMAIL / ADMIN_PASSWORD).

## Qué se modifica desde el panel
Productos (precio, stock, visibilidad, fotos, descuento), ajuste masivo de precios por categoría, importación CSV,
opciones de medidas/calibre/color por producto (JSON) y estado de pedidos con descarga del PDF.
El precio de cada línea del presupuesto lo calcula el servidor (`server/pricing.js`); nunca se confía en el precio del navegador.

## Usuarios y permisos del panel
Pestaña **Usuarios**: alta de personal con permisos (Productos, Pedidos, Ventas del día, Usuarios). Cada persona entra con su e-mail y contraseña
y solo ve las secciones permitidas. El administrador principal (`ADMIN_EMAIL`) siempre tiene todo y no se puede modificar desde el panel.

## Ventas del día
Pestaña **Ventas del día**: se registran las ventas del mostrador (productos, cantidades, precio, medio de pago); descuentan stock y se pueden anular.
El total del día suma también los pedidos web confirmados (estado pagado / en preparación / entregado). Se descarga un CSV del día. Horario de Argentina (UTC-3).

## PDF del presupuesto
`server/pdf.js` lo genera con el logo ALFARAN y se adjunta al e-mail del cliente y al tuyo. Descarga: `/api/quotes/:id/pdf?token=…`.

## Producción
- `NODE_ENV=production` y HTTPS (la cookie de sesión `alf_session` es HttpOnly, SameSite=Lax y Secure).
- Servir `client/dist` en tu dominio y `admin/dist` en otra dirección (ej. admin.tudominio.com), ambos con proxy `/api` y `/uploads` a la API.
- Reemplazá los links de Facebook, Instagram y TikTok en `client/src/lib.js`.
