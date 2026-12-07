# 🚀 Guía de Despliegue en Vercel (1 Clic) - ZeroPinchazo

Para que tus clientes tengan **cero asperezas** y puedan cotizar y pedir el auxilio en **3 segundos desde cualquier celular**, esta versión está optimizada para publicarse gratis en **Vercel**.

---

## 🌟 Método 1: Arrastrar y Soltar en Vercel (El más fácil)

1. Entra a [vercel.com](https://vercel.com) e inicia sesión con tu cuenta.
2. Si tienes la herramienta Vercel CLI o vinculas tu repositorio GitHub:
   - Sube la carpeta del proyecto a GitHub.
   - En Vercel haz clic en **"Add New Project"** e importa el repositorio.
   - Framework Preset: **Other** (lo detecta automáticamente como sitio estático de alto rendimiento).
   - Haz clic en **Deploy**.

¡En 15 segundos tendrás tu enlace tipo `https://zero-pinchazo.vercel.app` listo para compartir!

---

## ⚡ ¿Cómo funciona la experiencia sin fricción para el usuario?

1. **El cliente entra al link desde su teléfono.**
2. Presiona el botón verde grande: **"Usar Mi Ubicación Actual (1 Clic)"**.
   - El navegador obtiene sus coordenadas exactas por GPS.
3. El sistema traza la ruta real de conducción contra la posición del móvil de la vulcanización usando OSRM.
4. Muestra en pantalla:
   - **Distancia:** ej. `4.2 km`.
   - **Tiempo de llegada:** ej. `~10 min`.
   - **Presupuesto exacto:** ej. `$18.000 CLP`.
   - **Mapa con la ruta visual trazada.**
5. El cliente presiona el botón: **"Enviar Técnico a Mi Ubicación (WhatsApp)"**.
   - Le abre WhatsApp directamente con un mensaje formal precargado listo para enviar:
     > *"👋 ¡Hola ZeroPinchazo! Necesito el auxilio móvil urgente:*  
     > *📍 Ubicación: Av. Providencia 1234*  
     > *📏 Distancia: 4.2 km*  
     > *⏱️ Llegada aproximada: ~10 min*  
     > *💰 Presupuesto cotizado: $18.000 CLP*  
     > *👉 Por favor confirmar despacho del técnico."*

---

## 🤖 Todo lo que la página hace sola

**Ubicación del técnico siempre disponible (link del técnico):**
1. En tu panel abre ⚙️ Ajustes y presiona **"Copiar link para el celular del técnico"**.
2. Envíale ese link al técnico por WhatsApp. Lo abre en su celular y acepta el permiso de ubicación (solo la primera vez).
3. Desde ese momento su celular envía su posición a tu panel, que se actualiza sola en vivo y muestra "actualizada hace X min". Si pasan más de 15 minutos sin señal, el panel te avisa en rojo.
4. El técnico debe dejar la página abierta. La pantalla se mantiene encendida sola. Si la cierra, basta con volver a abrir el mismo link.
- La conexión usa el servicio gratuito **ntfy.sh** con un canal privado aleatorio (no hay que crear cuenta). El canal aparece en Ajustes: si usas el panel en otro equipo, copia ahí el mismo canal.
- **Opcional, para que funcione con la pantalla apagada:** instala en el celular del técnico la app gratuita **OwnTracks**, en modo HTTP, con la URL `https://ntfy.sh/<tu-canal>`. El panel entiende sus mensajes.
- Tu propio GPS ya no se usa para el técnico. Si vas con él, en "Manual" está el botón "Usar la ubicación de este dispositivo".

**Para el operador (link normal):**
- **Sigue al técnico en vivo:** si el técnico se mueve mucho, la cotización se actualiza sola. Si eliges una comuna a mano, el seguimiento queda en pausa (vuelve con el botón "Seguir técnico").
- **Cotiza sin presionar botones:** al pegar la dirección, o 1,5 segundos después de dejar de escribir, se calcula distancia, tiempo y precio.
- **Pega el mensaje completo del cliente:** si pegas algo como *"no me parte el auto, estoy en Av. Apoquindo 3000, Las Condes, +56 9 8765 4321"*, la página detecta sola la dirección, el teléfono del cliente y el tipo de servicio (batería o pinchazo).
- **Links y coordenadas:** acepta links largos de Google Maps y coordenadas, y busca sola el nombre de la calle para el mensaje. (Los links cortos `maps.app.goo.gl` no se pueden leer desde el navegador.)
- **Ajustes que se guardan solos** apenas cambias un valor.
- **Links precargados:** `?dir=Av. Providencia 1234&tel=987654321&servicio=bateria` o `?lat=-33.42&lng=-70.61` abren la página con la cotización ya calculada.

**Para el cliente (`?modo=cliente`):**
- En ⚙️ Ajustes presiona **"Copiar link para clientes"** y compártelo (WhatsApp, Instagram, Google Maps).
- Al abrirlo, el cliente ve una versión simple: se detecta su ubicación automáticamente, ve precio, tiempo y mapa, y con un botón te envía el pedido por WhatsApp.
- El cliente usa las tarifas y la posición del técnico definidas en el bloque `CONFIG` al inicio del script de `index.html` (o las del `.env` si la página se sirve desde el backend FastAPI, que además entrega el GPS real del móvil).

---

## ⚙️ ¿Cómo actualizar las tarifas o la ubicación del técnico?

En la esquina superior derecha de la página hay un icono de ajustes (⚙️ / sliders):
- Puedes cambiar la **posición GPS del móvil técnico** (latitud y longitud).
- Puedes ajustar el **cargo base ($15.000)**, el **precio por km ($1.200)** o el **número de WhatsApp de recepción**.
- Los cambios quedan guardados en tu navegador automáticamente.
- Para que **los clientes** vean tus tarifas, edita también el bloque `CONFIG` al inicio del script en `index.html` (número de WhatsApp, cargo base, precio por km, posición base del técnico).
