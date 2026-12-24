<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="img/logo-oscuro.png">
  <img src="img/logo-claro.png" alt="IG Archivo" width="420">
</picture>

**Descargá fotos, reels, historias y perfiles completos de Instagram en máxima calidad, desde el navegador**

Download Instagram photos, reels, stories and whole profiles in the highest quality, from your browser

**[⬇ Instalar · Install](https://raw.githubusercontent.com/MKLovecraft/ig-archivo/main/ig-archivo.user.js)**

[Español](#español) · [English](#english)

</div>

## Español

![Botones de descarga en una publicación y panel para descargar un perfil](img/captura.png)

IG Archivo agrega botones de descarga a Instagram. Baja la versión más grande que Instagram entrega a la web, sin volver a comprimirla.

### Qué hace

- **Un clic por foto o video:** al lado de compartir, un botón baja lo que estás viendo y otro baja todo el post.
- **Historias, destacadas y reels:** tienen sus propios botones en pantalla.
- **Perfil completo en ZIP:** publicaciones, reels, historias, destacadas, etiquetadas y foto de perfil. Los perfiles grandes se dividen en partes.
- **Tus guardados:** baja todos los posts y reels que guardaste, sin tope de cantidad.
- **Solo lo nuevo:** si repetís un perfil o tus guardados, baja únicamente lo que falta.
- **Repetir historias (opcional):** cada historia se queda hasta que pases vos.
- **Clic derecho:** las mismas opciones sobre fotos, reels e historias. Con Mayús + clic derecho sale el menú normal.
- **Entrar donde quieras:** Instagram puede abrir en tu perfil, Reels o tus guardados en vez del feed.
- **En español e inglés:** se cambia en el engranaje.

### Instalar

1. Instalá [Tampermonkey](https://www.tampermonkey.net/) en tu navegador.
2. En Chrome, Edge o Brave, abrí los detalles de la extensión y activá **Permitir scripts de usuario**. En Firefox no hace falta.
3. Abrí **[Instalar](https://raw.githubusercontent.com/MKLovecraft/ig-archivo/main/ig-archivo.user.js)** y confirmá.
4. Recargá Instagram. El logo y un engranaje aparecen abajo a la derecha.

Tampermonkey avisa o actualiza solo cuando hay una versión nueva, según cómo lo tengas configurado.

### Ajustes

<img src="img/ajustes.png" alt="Ajustes de IG Archivo" width="400">

### Descargar un perfil

Abrí el perfil, tocá el logo y después **Descargar perfil**. En **Modo y calidad** elegís cómo:

| Modo | Cómo funciona |
|---|---|
| **Libre** | Desplaza la página y guarda lo que Instagram ya carga. Casi no hace consultas extra. |
| **Directo, sin topes** | Consulta el perfil sin desplazarlo. Es el que más puede marcar la cuenta. |
| **Directo, con topes** | Igual, con pausas largas y límites por hora y por día. |

En **Velocidad** podés elegir **Media** o **Tranquila**: baja de a un archivo y con pausas. Conviene para perfiles o guardados grandes.

Si Instagram avisa de demasiada actividad, el script se detiene.

### Descargar tus guardados

Abrí tu perfil o tu página de guardados, tocá el logo y después **Descargar mis guardados**. Si abrís una de tus carpetas de guardados, también podés bajar solo esa. Si lo detenés, la próxima vez sigue donde quedó.

### Tené en cuenta

- Ningún descargador puede garantizar que Instagram no avise o limite tu cuenta.
- El archivo original que subió cada persona no se puede obtener: Instagram ya lo comprimió.
- De las cuentas privadas solo se puede bajar lo que ya podés ver.
- Respetá los derechos de autor y la privacidad de los demás.

## English

![Download buttons on a post and the panel to download a profile](img/screenshot.png)

IG Archivo adds download buttons to Instagram. It saves the largest version Instagram serves to the web, without compressing it again.

### What it does

- **One click per photo or video:** next to share, one button saves what you're viewing and the other saves the whole post.
- **Stories, highlights and reels:** they have their own on-screen buttons.
- **Whole profile as ZIP:** posts, reels, stories, highlights, tagged posts and profile picture. Large profiles are split into parts.
- **Your saved posts:** downloads every post and reel you've saved, however many there are.
- **Only what's new:** run a profile or your saved posts again and it downloads just what's missing.
- **Repeat stories (optional):** each story stays until you move on.
- **Right-click:** the same options on photos, reels and stories. Shift + right-click opens the normal menu.
- **Start where you like:** Instagram can open on your profile, Reels or your saved posts instead of the feed.
- **In English and Spanish:** change it in the gear menu.

### Install

1. Install [Tampermonkey](https://www.tampermonkey.net/) in your browser.
2. In Chrome, Edge or Brave, open the extension's details and turn on **Allow User Scripts**. Firefox doesn't need this.
3. Open **[Install](https://raw.githubusercontent.com/MKLovecraft/ig-archivo/main/ig-archivo.user.js)** and confirm.
4. Reload Instagram. The logo and a gear appear at the bottom right.

Tampermonkey notifies you or updates by itself when there's a new version, depending on your settings.

### Settings

<img src="img/settings.png" alt="IG Archivo settings" width="400">

### Download a profile

Open the profile, click the logo and then **Download profile**. Under **Mode and quality** you choose how:

| Mode | How it works |
|---|---|
| **Free** | Scrolls the page and saves what Instagram already loads. Makes almost no extra requests. |
| **Direct, no limits** | Queries the profile without scrolling. The most likely to get your account flagged. |
| **Direct, with limits** | The same, with long pauses and hourly and daily limits. |

Under **Speed** you can pick **Medium** or **Calm**: one file at a time, with pauses. Best for large profiles or saved lists.

If Instagram warns about too much activity, the script stops.

### Download your saved posts

Open your profile or your saved page, click the logo and then **Download my saved posts**. Open one of your saved collections to download just that one. If you stop it, next time it continues where it left off.

### Keep in mind

- No downloader can guarantee that Instagram won't warn or limit your account.
- The original file each person uploaded can't be obtained: Instagram has already compressed it.
- For private accounts, you can only download what you can already see.
- Respect other people's copyright and privacy.

---

Proyecto independiente, sin relación con Instagram ni con Meta · Independent project, not affiliated with Instagram or Meta.

GPL-3.0. Algunas consultas y cabeceras provienen de · Some queries and headers come from [IG Helper](https://github.com/SN-Koarashi/ig-helper), SN-Koarashi (GPL-3.0). Incluye · Includes [Mediabunny](https://mediabunny.dev) 1.34.5 (MPL-2.0, [`LICENSE-mediabunny`](LICENSE-mediabunny)).
