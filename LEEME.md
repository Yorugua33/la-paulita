# La Pauli · cómo publicar esta versión

## 1. Reglas de Firebase (obligatorio, 1 minuto)
Firebase → Firestore Database → pestaña **Reglas** → borrá todo, pegá el contenido de `firestore.rules` y tocá **Publicar**.
(Esta versión agrega permisos para `settings`, donde se guardan alias, WhatsApp, envío y repartidores.)

## 2. Subir a GitHub
En tu repositorio: **Add file → Upload files** y arrastrá estos 8 archivos juntos, después **Commit changes**:
`index.html`, `sw.js`, `manifest.webmanifest`, `firestore.rules`, `logo.svg`, `lapauli-192.png`, `lapauli-512.png`, `lapauli-maskable.png`.
Vercel publica solo. Cuando diga *Ready*, entrá a la página y apretá Ctrl + F5.

## 3. Primer uso (Panel → ingresá con tu usuario)
1. **Negocio:** completá alias para transferencias, WhatsApp, costo de envío, pedido mínimo, repartidores y la ubicación de la cocina (latitud y longitud de Google Maps). Tildá «Estamos recibiendo pedidos» cuando estés habilitada para vender.
2. **Productos → Cargar menú inicial.** Después editá cada producto: cargá tus **costos** reales, precios, stock y fotos.
3. Los precios iniciales son de ejemplo. Ajustalos antes de abrir.
