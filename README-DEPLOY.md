# Reservaciones · publicar en Firebase Hosting

Contenido: `public/index.html` (la página), `public/img/` (logos) y `firebase.json`.
Es una página estática: no necesita servidor ni base de datos.

## IMPORTANTE: no pise el sitio de P-G
Si usa el MISMO proyecto de Firebase que P-G (perdidas-y-ganancias-86a6c), el sitio por defecto
es el de P-G y `firebase deploy` lo sobrescribiría. Cree un sitio aparte:

    firebase hosting:sites:create reservaciones-igneltech     # el nombre debe ser único
    # y en firebase.json agregue, dentro de "hosting":   "site": "reservaciones-igneltech",

(O use un proyecto de Firebase nuevo solo para reservas; entonces no hace falta nada de lo anterior.)

## Pasos
1. Una sola vez:  `npm install -g firebase-tools`  y  `firebase login`
2. En esta carpeta:  `firebase use --add`  (elija el proyecto)
3. Publicar:  `firebase deploy --only hosting`
4. Abra la URL que le muestra la terminal y pruebe una reserva completa desde el celular.

## Dónde se cambian las cosas (arriba del <script> en public/index.html)
- WHATSAPP: número que recibe las reservas.
- HORARIO: hora de apertura, cierre y cada cuántos minutos hay turnos.
- LOCALES: lista de locales y a qué marca pertenecen.
- FECHAS_BLOQUEADAS: fechas cerradas por local (formato AAAA-MM-DD).
- Colores de cada marca: variables --ac en las clases .theme-parrillita y .theme-anoslocos.

## Qué NO hace todavía
No controla cupos ni mesas: la reserva es una solicitud que llega por WhatsApp (con PDF adjunto
a mano, como antes). El control de cupos y el panel llegan con la API de reservas.
