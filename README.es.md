<p align="center">
<a href="README.md"><img src="images/lang-en.webp" alt="English" height="36"></a>
<a href="README.ar.md"><img src="images/lang-ar.webp" alt="العربية" height="36"></a>
<a href="README.fr.md"><img src="images/lang-fr.webp" alt="Français" height="36"></a>
<a href="README.es.md"><img src="images/lang-es-on.webp" alt="Español" height="36"></a>
</p>

<p align="center"><img src="images/hero-es.webp" alt="Zellock: tus secretos, sellados como un riad. La aplicación de escritorio con una lista de accesos." width="100%"></p>

<div align="center">

**Zellock es un gestor de contraseñas gratuito para Windows, Linux y Android.**<br>Guarda tus contraseñas, llaves de acceso, códigos de dos factores, tarjetas y notas en una bóveda cifrada en tu dispositivo.

## Descargar

<a href="https://play.google.com/store/apps/details?id=com.zellock.app"><img src="images/get-android.webp" alt="Android (Google Play)" height="68"></a>
<a href="https://apps.microsoft.com/detail/9NRK923D6XW0"><img src="images/get-msstore.webp" alt="Windows (Microsoft Store)" height="68"></a><br>
<a href="https://github.com/javamohammed/zellock/releases/download/v0.1.1/Zellock_0.1.1_x64-setup.exe"><img src="images/get-windows.webp" alt="Windows (.exe)" height="68"></a>
<a href="https://github.com/javamohammed/zellock/releases/download/v0.1.1/Zellock_0.1.1_amd64.deb"><img src="images/get-deb.webp" alt="Debian / Ubuntu (.deb)" height="68"></a><br>
<a href="https://github.com/javamohammed/zellock/releases/download/v0.1.1/Zellock_0.1.1_x86_64.flatpak"><img src="images/get-flatpak.webp" alt="Linux (Flatpak)" height="68"></a>
<a href="https://github.com/javamohammed/zellock/releases/download/v0.1.1/Zellock_0.1.1_amd64.AppImage"><img src="images/get-appimage.webp" alt="Linux (AppImage)" height="68"></a>

</div>

<p align="center"><img src="images/band.webp" alt="" width="100%"></p>

## Qué hace

<table>
<tr>
<td width="50%" valign="top"><img src="images/icon-finger.webp" alt="" width="48"><br><b>Rellena por ti</b><br>Contraseñas, tarjetas y direcciones, en el navegador y en las aplicaciones de Android.</td>
<td width="50%" valign="top"><img src="images/icon-key.webp" alt="" width="48"><br><b>Llaves de acceso</b><br>Entra sin contraseña, en el navegador y en Android 14 o posterior.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="images/icon-clock.webp" alt="" width="48"><br><b>Códigos de dos factores</b><br>Los códigos TOTP junto a la contraseña, con lectura de códigos QR en el teléfono.</td>
<td width="50%" valign="top"><img src="images/icon-dice.webp" alt="" width="48"><br><b>Contraseñas fuertes</b><br>Una nueva para cada sitio, con la longitud que elijas.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="images/icon-shield.webp" alt="" width="48"><br><b>Revisión de seguridad</b><br>Encuentra contraseñas débiles, repetidas, antiguas o filtradas.</td>
<td width="50%" valign="top"><img src="images/icon-refresh.webp" alt="" width="48"><br><b>Sincronización cifrada</b><br>Con tu propia cuenta de Google Drive, Dropbox o WebDAV. Puedes conectar varias.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="images/icon-card.webp" alt="" width="48"><br><b>Más que accesos</b><br>Tarjetas, notas seguras, identidades, carpetas y campos adicionales.</td>
<td width="50%" valign="top"><img src="images/icon-upload.webp" alt="" width="48"><br><b>Tus datos son tuyos</b><br>Importa desde Chrome, Bitwarden, KeePass o CSV. Exporta cuando quieras.</td>
</tr>
</table>

## En tu navegador

La extensión funciona con la aplicación Zellock del mismo ordenador. Instálala en **[Google Chrome](https://chromewebstore.google.com/detail/feccemabnemklmciomfphkpjcofeolik)** o **[Microsoft Edge](https://microsoftedge.microsoft.com/addons/detail/cnpjccpkpcifmkmbagkipijjcmmajacb)**. Está en revisión en la tienda de Firefox.

<p align="center"><img src="images/browser-es.webp" alt="La extensión: bóveda, código de dos factores y generador de contraseñas." width="100%"></p>

## En tu teléfono

La aplicación de Android se abre con tu huella y se sincroniza con tu ordenador. Está disponible en [Google Play](https://play.google.com/store/apps/details?id=com.zellock.app).

<p align="center"><img src="images/phone.webp" alt="La aplicación de Android: apertura con huella, ajustes, sincronización y revisión de seguridad." width="100%"></p>

## Cómo se protege tu bóveda

<table>
<tr><td><b>Cifrado</b></td><td>XChaCha20-Poly1305, con una clave distinta para cada elemento</td></tr>
<tr><td><b>Contraseña maestra</b></td><td>Se convierte en clave con Argon2id. Nunca sale de tu dispositivo</td></tr>
<tr><td><b>Sincronización</b></td><td>Tu nube solo guarda archivos cifrados. Ni la nube ni el desarrollador pueden leerlos</td></tr>
<tr><td><b>Búsqueda de filtraciones</b></td><td>Solo se envían los 5 primeros caracteres de una huella SHA-1, nunca la contraseña</td></tr>
<tr><td><b>Apertura</b></td><td>Huella en Android, Windows Hello en Windows, y bloqueo automático</td></tr>
</table>

> **Importante:** Si olvidas tu contraseña maestra, nadie puede recuperarla. Crea una clave de recuperación en los ajustes y guárdala en un lugar seguro.

<p align="center"><img src="images/band.webp" alt="" width="100%"></p>

## Primeros pasos

1. **Instala** Zellock con el archivo de tu sistema.
2. **Crea tu bóveda** con una contraseña maestra larga que no uses en ningún otro sitio.
3. **Importa** tus contraseñas desde tu navegador o tu gestor anterior.
4. **Conecta la extensión**: pulsa su botón, elige conectar y acepta en Zellock.

La versión de Microsoft Store se actualiza sola. El instalador aún no está firmado, así que Windows puede mostrar un aviso de SmartScreen. Compara el archivo con la huella SHA-256 de abajo.

La versión Flatpak no puede conectarse con la extensión. En Debian, Ubuntu o Mint usa para ello el archivo `.deb`.

<details>
<summary><b>Comandos de Linux</b></summary>

<div dir="ltr">

```
sudo apt install ./Zellock_0.1.1_amd64.deb
flatpak install --user ./Zellock_0.1.1_x86_64.flatpak
chmod +x Zellock_0.1.1_amd64.AppImage && ./Zellock_0.1.1_amd64.AppImage
```

</div>

</details>

<details>
<summary><b>Comprueba el archivo (SHA-256)</b></summary>

<div dir="ltr">

```
310332432dee095803f7233885fb1b25f344ff41278af62065985cbf36d0bb17  Zellock_0.1.1_x64-setup.exe
b6d2c8137c71f41ad2e9e316cccc6eea5b8bc0324fc32cf183f3111dc46766b7  Zellock_0.1.1_amd64.deb
35ff6e89028901a8c953ce17642b2e70bfc8287a69c025ca647358efb9dac438  Zellock_0.1.1_x86_64.flatpak
75c162359feedd86ef706ad181a176b5f0a4c8cd233bf3b6652537a38f65d522  Zellock_0.1.1_amd64.AppImage
```

</div>

</details>

## Preguntas

<details>
<summary><b>¿Es gratis de verdad?</b></summary>

Sí. Todas las funciones son gratis y sin anuncios. Las donaciones son opcionales y no desbloquean nada.

</details>

<details>
<summary><b>¿Necesito una cuenta?</b></summary>

No. Zellock no tiene cuentas ni servidor propio. La sincronización usa tu propia nube, y solo si la activas.

</details>

<details>
<summary><b>¿Está aquí el código fuente?</b></summary>

No. Este repositorio solo contiene las descargas.

</details>

<p align="center"><img src="images/band.webp" alt="" width="100%"></p>

<div align="center">

[Documento técnico de seguridad (inglés)](docs/WHITEPAPER.md) · [Política de privacidad](https://javamohammed.github.io/privacy-zellock.html) · [Apoya Zellock en Ko-fi](https://ko-fi.com/zellock) · Contacto: [atlasia.labs@gmail.com](mailto:atlasia.labs@gmail.com)

© Atlasia Labs. Todos los derechos reservados.

</div>
