# La Pauli: cómo publicarla con mapa real y GPS

## 1. Crear la base de datos (Firebase, gratis)
1. Entrá a https://console.firebase.google.com y creá un proyecto llamado "la-paulita".
2. Menú **Firestore Database** → Crear base de datos → ubicación `southamerica-east1` → modo producción.
3. En la pestaña **Reglas**, borrá todo, pegá el contenido de `firestore.rules` y tocá Publicar.
4. Menú **Authentication** → Comenzar → activá **Correo electrónico/contraseña**.
   En **Usuarios** → Agregar usuario: creá uno para la cocina y uno para cada repartidor.
5. Configuración del proyecto (engranaje) → **Tus apps** → ícono web `</>` → registrá la app.
   Copiá los valores `apiKey`, `authDomain`, `projectId` y `appId`.

## 2. Configurar la app
Abrí `index.html` con el Bloc de notas y buscá estas dos líneas cerca del final:
- `const firebaseConfig=...`: pegá ahí los 4 valores del paso 5.
- `const LOCAL=[-37.1099,-56.8566]`: poné la ubicación real del local. En Google Maps, clic derecho sobre el local y copiá los números.

## 3. Publicarla (Netlify, gratis)
1. Entrá a https://app.netlify.com/drop.
2. Arrastrá la carpeta `la-paulita` completa. En segundos te da un link `https://...netlify.app`.
3. En Firebase → Authentication → Configuración → **Dominios autorizados**, agregá ese dominio.

## Cómo se usa
- **Clientes:** abren el link, piden y siguen el pedido en el mapa de Pinamar. Con el código (LP-12345) o el link `#pedido-LP-12345` lo siguen desde cualquier celular.
- **Cocina:** tocan *Panel del local*, ingresan y avanzan cada pedido por etapas.
- **Repartidor:** ingresa desde su celular, toca *Retirar y salir* y acepta el permiso de ubicación.
  Tiene que dejar esa pantalla abierta durante el viaje; la moto se mueve en el mapa del cliente con su GPS real.

## Notas
- La dirección del cliente se ubica en el mapa automáticamente con OpenStreetMap. Si alguna no aparece, el seguimiento igual funciona, solo sin la casita en el mapa.
- Si en algún momento tenés muchos pedidos por día, conviene pasar el mapa a un proveedor pago como MapTiler o Mapbox (tienen planes gratis generosos).

## App instalable
- **Android / compu (Chrome):** al entrar aparece el botón *Instalar app* arriba. También desde el menú ⋮ → *Instalar app*.
- **iPhone (Safari):** botón Compartir → *Agregar a pantalla de inicio*.
Se abre a pantalla completa con su ícono, como una app normal.
