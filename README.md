# IG Archivo

[English](README.en.md) · **Español**

Script para descargar contenido de Instagram desde el navegador, en la versión más grande que Instagram entrega a la web y sin recomprimir.

**[Instalar](https://raw.githubusercontent.com/MKLovecraft/ig-archivo/main/ig-archivo.user.js)** (necesitas [Tampermonkey](https://www.tampermonkey.net/))

## Qué hace

- **Botones junto a compartir:** uno baja la foto o el vídeo que estás viendo y otro baja todo el post.
- **Historias, destacadas y reels:** botones propios en pantalla.
- **Clic derecho:** las mismas opciones sobre fotos y vídeos. Con Mayús + clic derecho sale el menú normal.
- **Perfil completo en ZIP:** publicaciones, reels, historias, destacadas, etiquetadas y foto de perfil. Los perfiles grandes se dividen en partes.
- **Solo lo nuevo:** si repites un perfil, baja únicamente lo que falta.
- **Repetir historias:** cada historia se queda hasta que pases tú.
- **Idioma:** español o inglés, en el engranaje.
- **Página de inicio:** al entrar puede abrir tu perfil, Reels o tus guardados en vez del feed.

## Instalación

1. Instala Tampermonkey.
2. En Chrome, Edge o Brave, abre los detalles de la extensión y activa **Permitir scripts de usuario**.
3. Abre el enlace **Instalar** y confirma.
4. Recarga Instagram. Aparecen el logo y un engranaje abajo a la derecha.

## Modos para perfiles

| Modo | Cómo funciona |
|---|---|
| Libre | Desplaza la página y guarda lo que Instagram ya carga. Casi no hace consultas extra. |
| Directo, sin topes | Consulta el perfil sin desplazarlo. Es el que más puede marcar la cuenta. |
| Directo, con topes | Igual, con pausas largas y límites por hora y por día. |

Si Instagram avisa de demasiada actividad, el script se detiene.

## Límites

- Ningún descargador puede garantizar que Instagram no avise o limite tu cuenta.
- El original que subió cada persona no se puede obtener: Instagram ya lo comprimió.
- De las cuentas privadas solo se puede bajar lo que ya puedes ver.
- Es un proyecto independiente, sin relación con Instagram ni con Meta.

Respeta los derechos de autor y la privacidad de los demás.

## Créditos y licencia

GPL-3.0. Algunas consultas y cabeceras provienen de [IG Helper](https://github.com/SN-Koarashi/ig-helper), de SN-Koarashi (GPL-3.0). Incluye [Mediabunny](https://mediabunny.dev) 1.34.5 (MPL-2.0, ver `LICENSE-mediabunny`) para unir vídeo y audio.
