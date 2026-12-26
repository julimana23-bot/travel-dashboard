# Roadmap

Ideas y cambios que queremos hacer más adelante. Lo ya hecho está al final.

## Próximos pasos

### 1. Importar con IA (API de Claude)
Que al subir un Excel o pegar el link de una planilla, una IA interprete cada pestaña y arme el viaje: paradas, noches, hospedajes, día a día, gastos y pendientes. Es lo que hoy se hace a mano pasándole el link a Claude.

- **Por qué hace falta un servidor:** el sitio está en GitHub Pages (estático), que no puede guardar una clave de API de forma segura. Hay que sumar un backend chico, por ejemplo un **Cloudflare Worker** o una función de Vercel, que guarde la clave de Anthropic y llame a la API.
- **Flujo:** el navegador lee el Excel (SheetJS, como hoy) → manda las filas al Worker → el Worker le pide a Claude que devuelva el viaje en el mismo formato JSON que usa la app (`stops`, `itinerary`, `expenses`, `transport`, `notes`) → la app lo muestra en la pantalla de revisión de siempre, para corregir antes de importar.
- **Modelo:** uno chico y barato alcanza (Haiku), con salida estructurada (JSON schema / tool use) para que el formato no falle. Unos centavos por importación.
- **Límites:** si lo usa otra gente, poner un límite por usuario o por día para que no se dispare el costo, y no guardar las planillas en el servidor.
- **Plan B:** si la IA falla o no hay conexión, seguir usando el importador actual (sin IA).

### 2. Cuentas, base de datos y sincronización
Hoy los viajes que se agregan desde la app quedan solo en el navegador: si se borran los datos del navegador se pierden, y no se sincronizan entre celular y compu.

- Login (email o Google) y una base de datos, por ejemplo **Supabase** (Postgres + auth) o Firebase.
- Migrar los viajes de `localStorage` y los que están escritos en `app.js` a la base, por usuario.
- Generalizar lo que hoy está pensado para un solo usuario: ciudad de origen (hoy fija en Buenos Aires), con quién viajás (hoy Solo / With GF; sumar **With friends**, familia, etc.), metas propias, moneda.
- Con esto, la misma base sirve para el Worker de la IA (punto 1) y para la comunidad (punto 3).

### 3. Comunidad
- Perfil público opcional con tu mapa y tus viajes terminados.
- Ver adónde fueron tus amigos y pedir recomendaciones a quien ya estuvo en un lugar.
- Botón **"Planear este viaje"** en un viaje compartido: copiarlo a tu cuenta como viaje próximo y adaptarlo.

### Privacidad (aplica a todo lo anterior)
- Viajes próximos y en curso: **privados por defecto**; mostrarlos solo cuando terminan (publicar que vas a estar afuera es avisar que tu casa queda vacía).
- Direcciones, códigos de reserva, gastos y notas: privados por defecto.
- Si en un viaje aparecen otras personas, que puedan decidir si se las muestra.

### Más chicos
- Copiar un viaje como texto para mandar por WhatsApp (además del link).
- Tipo de viaje **With friends**, con su filtro.
- Importador sin IA: en una misma parada con dos hoteles (ej. Glencoe + Inverness) se pierde el segundo; separarlo en dos paradas.

## Hecho
- Compartir un viaje como guía de solo lectura (link con el viaje adentro, sin datos privados; gastos opcionales).
- Importador de Excel mejorado para el formato de la planilla "Viajes": columna País, "(base en X)", hospedajes sin dirección en el nombre, gastos en pares concepto/monto, pendientes a Notas, ubicación online de lugares nuevos.
- Viajes próximos (no suman hasta que empiezan; borde punteado en el mapa).
- Ubicación online (OpenStreetMap) de lugares que la app no conoce.
