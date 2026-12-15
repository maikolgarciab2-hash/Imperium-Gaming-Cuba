# Imperium-Gaming-Cuba

**IMPERIUM GAMING** es una tienda estática para ofrecer recargas de diamantes, pases y membresías de Free Fire en Cuba.

## Características

- Catálogo organizado por juegos y categorías
- Pedido directo por WhatsApp
- Perfil, reseñas y estadísticas editables
- Seguimiento de órdenes en el dispositivo
- Panel administrativo protegido por contraseña local
- Asistente para cambios rápidos de productos y configuración
- Recursos gráficos incluidos y diseño adaptable a móviles

## Publicar en GitHub Pages

1. Sube todos los archivos del repositorio a la rama principal.
2. Abre **Settings > Pages**.
3. En **Build and deployment**, selecciona **Deploy from a branch**.
4. Elige `main` y la carpeta `/ (root)`.
5. Guarda y espera a que GitHub genere la URL pública.

## Administración

Toca cinco veces el logo del perfil para abrir el panel.

- Contraseña inicial: `imperium123`
- Los datos se guardan en `localStorage` del navegador.
- Cambia la contraseña desde **Panel Admin > Ajustes**.
- Para publicar cambios para todos los clientes, usa **Copiar datos para publicar** y pega el contenido exportado en `const PUBLISHED=`.

## Archivos principales

- `index.html`: sitio, estilos, datos y administración.
- `*.svg`: recursos gráficos locales.
