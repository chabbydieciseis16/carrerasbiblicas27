# Turbo Héroes: carreras bíblicas

by Nabby Ministerio

Juego de carreras en 3D con personajes de la Biblia. Funciona en computadora y celular, sin instalar nada y sin cuenta.

## Publicarlo en GitHub Pages

1. Crea un repositorio público en GitHub.
2. Entra a **Add file → Upload files** y arrastra todos los archivos de esta carpeta. `index.html` debe quedar en la raíz, no dentro de otra carpeta.
3. Toca **Commit changes**.
4. Abre **Settings → Pages**. En *Source* elige **Deploy from a branch**, en *Branch* elige **main** y **/ (root)**, y toca **Save**.
5. Espera uno o dos minutos. Tu juego queda en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPOSITORIO/`.

Para actualizarlo, sube otra vez los archivos encima de los anteriores.

## Instalarlo como aplicación

- **Computadora:** ábrelo en Chrome o Edge y toca **Instalar en este aparato**, o el ícono de instalar de la barra de dirección. Queda en el escritorio y en el menú Inicio.
- **Android:** ábrelo en Chrome, menú de tres puntos, **Instalar app**.
- **iPhone:** ábrelo en Safari, **Compartir → Agregar a inicio**.

## Jugar con amigos

1. Entra a **Jugar con amigos → Crear sala**.
2. Comparte la invitación, el código QR o el código de 6 letras.
3. Cada quien elige personaje en su propio aparato. Caben 8 jugadores.

La página de quien crea la sala lleva la carrera, así que debe quedar abierta.

## Controles

| Acción | Control N64 | Teclado J1 | Teclado J2 | Celular |
|---|---|---|---|---|
| Acelerar | A | W | ↑ | solo |
| Girar | Palanca | A / D | ← / → | pulgar izquierdo |
| Frenar | B | S | ↓ | B |
| Saltar y derrapar | R | Espacio | Shift derecho | R |
| Usar poder | Z | E | Enter | Z |
| Cámara | C ▲ | Q | − | |
| Pausa | START | Esc | P | II |

Los controles N64 USB funcionan con Chrome o Edge en computadora. Si algún botón no coincide, usa **Controles y ajustes → Configurar N64**.

## Qué se guarda

Los mejores tiempos y la tabla de campeones y las copas ganadas se guardan en cada navegador. No hay servidor ni base de datos.

## Con qué está hecho

three.js, PeerJS y qrcode-generator (licencia MIT), y las letras Lilita One y Nunito (SIL Open Font License). Para reunir a los jugadores de una sala se usa el servidor público gratuito de PeerJS; después los datos de la carrera van de navegador a navegador cuando la red lo permite.
