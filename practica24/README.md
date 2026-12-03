# Frontend-Web-Practicas

## PRACTICA 23 - El Gimnasio Instalable, PWA

#### 1. ¿cuáles son los tres requisitos de una PWA y qué hace cada uno?
- HTTPS (o localhost): asegura la conexión para permitir la instalación y el Service Worker.
- Manifiesto (manifest.webmanifest): define el nombre, colores e íconos para instalarla.
- Service Worker (sw.js): maneja la caché para que funcione sin internet.
#### 2. ¿qué archivos generó vite-plugin-pwa en dist/ y para qué sirve cada uno?
- manifest.webmanifest: datos de la app para poder instalarla.
- sw.js: controla la caché y el modo sin conexión.
- registerSW.js: registra el Service Worker en el navegador.
#### 3. ¿por qué las clases usan NetworkFirst y las imágenes CacheFirst?
Las clases cambian seguido, así que primero busca datos nuevos en la red y usa caché solo si no hay internet. Las imágenes casi no cambian, así que las carga directo de caché para ir más rápido.
#### 4. ¿qué diferencia hay entre una PWA y una aplicación híbrida?
La PWA se instala directo desde el navegador sin usar tiendas de apps; la híbrida se empaqueta para subirse a Play Store o App Store y tiene más acceso al hardware.
#### 5. ¿por qué en npm run dev no hay service worker?
Porque en desarrollo Vite recarga los cambios al instante; si hubiera un Service Worker cacheando archivos, no verías tus cambios en tiempo real.