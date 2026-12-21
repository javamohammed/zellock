<p align="center">
<a href="README.md"><img src="images/lang-en-on.webp" alt="English" height="36"></a>
<a href="README.ar.md"><img src="images/lang-ar.webp" alt="العربية" height="36"></a>
<a href="README.fr.md"><img src="images/lang-fr.webp" alt="Français" height="36"></a>
<a href="README.es.md"><img src="images/lang-es.webp" alt="Español" height="36"></a>
</p>

<p align="center"><img src="images/hero-en.webp" alt="Zellock: your secrets, sealed like a riad. The desktop app with a list of logins." width="100%"></p>

<div align="center">

**Zellock is a free password manager for Windows, Linux and Android.**<br>It keeps your passwords, passkeys, two-factor codes, cards and notes in a vault encrypted on your device.

## Download

<a href="https://play.google.com/store/apps/details?id=com.zellock.app"><img src="images/get-android.webp" alt="Android (Google Play)" height="68"></a>
<a href="https://apps.microsoft.com/detail/9NRK923D6XW0"><img src="images/get-msstore.webp" alt="Windows (Microsoft Store)" height="68"></a><br>
<a href="https://github.com/javamohammed/zellock/releases/download/v0.1.1/Zellock_0.1.1_x64-setup.exe"><img src="images/get-windows.webp" alt="Windows (.exe)" height="68"></a>
<a href="https://github.com/javamohammed/zellock/releases/download/v0.1.1/Zellock_0.1.1_amd64.deb"><img src="images/get-deb.webp" alt="Debian / Ubuntu (.deb)" height="68"></a><br>
<a href="https://github.com/javamohammed/zellock/releases/download/v0.1.1/Zellock_0.1.1_x86_64.flatpak"><img src="images/get-flatpak.webp" alt="Linux (Flatpak)" height="68"></a>
<a href="https://github.com/javamohammed/zellock/releases/download/v0.1.1/Zellock_0.1.1_amd64.AppImage"><img src="images/get-appimage.webp" alt="Linux (AppImage)" height="68"></a>

</div>

<p align="center"><img src="images/band.webp" alt="" width="100%"></p>

## What it does

<table>
<tr>
<td width="50%" valign="top"><img src="images/icon-finger.webp" alt="" width="48"><br><b>Fills for you</b><br>Passwords, cards and addresses, in your browser and in Android apps.</td>
<td width="50%" valign="top"><img src="images/icon-key.webp" alt="" width="48"><br><b>Passkeys</b><br>Sign in without a password, in the browser and on Android 14 or later.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="images/icon-clock.webp" alt="" width="48"><br><b>Two-factor codes</b><br>TOTP codes next to the password, with QR scanning on the phone.</td>
<td width="50%" valign="top"><img src="images/icon-dice.webp" alt="" width="48"><br><b>Strong passwords</b><br>A new one for every site, at the length you choose.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="images/icon-shield.webp" alt="" width="48"><br><b>Security check</b><br>Finds weak, reused, old and leaked passwords.</td>
<td width="50%" valign="top"><img src="images/icon-refresh.webp" alt="" width="48"><br><b>Encrypted sync</b><br>Through your own Google Drive, Dropbox or WebDAV. You can connect several.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="images/icon-card.webp" alt="" width="48"><br><b>More than logins</b><br>Cards, secure notes, identities, folders and extra fields.</td>
<td width="50%" valign="top"><img src="images/icon-upload.webp" alt="" width="48"><br><b>Yours to move</b><br>Import from Chrome, Bitwarden, KeePass or CSV. Export at any time.</td>
</tr>
</table>

## In your browser

The extension works with the Zellock app on the same computer. Get it for **[Google Chrome](https://chromewebstore.google.com/detail/feccemabnemklmciomfphkpjcofeolik)** or **[Microsoft Edge](https://microsoftedge.microsoft.com/addons/detail/cnpjccpkpcifmkmbagkipijjcmmajacb)**. It is in review at the Firefox store.

<p align="center"><img src="images/browser-en.webp" alt="The browser extension: vault, two-factor code and password generator." width="100%"></p>

## On your phone

The Android app opens with your fingerprint and syncs with your computer. Get it on [Google Play](https://play.google.com/store/apps/details?id=com.zellock.app).

<p align="center"><img src="images/phone.webp" alt="The Android app: fingerprint unlock, settings, sync and security check." width="100%"></p>

## How your vault is protected

<table>
<tr><td><b>Encryption</b></td><td>XChaCha20-Poly1305, with a separate key for each entry</td></tr>
<tr><td><b>Master password</b></td><td>Turned into a key with Argon2id. It never leaves your device</td></tr>
<tr><td><b>Sync</b></td><td>Your cloud only stores encrypted files. Neither the cloud nor the developer can read them</td></tr>
<tr><td><b>Leak check</b></td><td>Only the first 5 characters of a SHA-1 fingerprint are sent, never the password</td></tr>
<tr><td><b>Unlock</b></td><td>Fingerprint on Android, Windows Hello on Windows, and automatic locking</td></tr>
</table>

> [!IMPORTANT]
> If you forget your master password, nobody can recover it. Create a recovery key in the settings and keep it somewhere safe.

<p align="center"><img src="images/band.webp" alt="" width="100%"></p>

## Get started

1. **Install** Zellock with the file for your system.
2. **Create your vault** with a long master password that you use nowhere else.
3. **Import** your passwords from your browser or your old manager, if you have any.
4. **Connect the extension**: click its toolbar button, choose Connect, and approve in Zellock.

The Microsoft Store version updates itself. The installer is not code-signed yet, so Windows may show a SmartScreen warning. Compare the file with the SHA-256 below.

The Flatpak version cannot connect to the browser extension. On Debian, Ubuntu or Mint, use the `.deb` file for that.

<details>
<summary><b>Linux commands</b></summary>

<div dir="ltr">

```
sudo apt install ./Zellock_0.1.1_amd64.deb
flatpak install --user ./Zellock_0.1.1_x86_64.flatpak
chmod +x Zellock_0.1.1_amd64.AppImage && ./Zellock_0.1.1_amd64.AppImage
```

</div>

</details>

<details>
<summary><b>Check your download (SHA-256)</b></summary>

<div dir="ltr">

```
310332432dee095803f7233885fb1b25f344ff41278af62065985cbf36d0bb17  Zellock_0.1.1_x64-setup.exe
b6d2c8137c71f41ad2e9e316cccc6eea5b8bc0324fc32cf183f3111dc46766b7  Zellock_0.1.1_amd64.deb
35ff6e89028901a8c953ce17642b2e70bfc8287a69c025ca647358efb9dac438  Zellock_0.1.1_x86_64.flatpak
75c162359feedd86ef706ad181a176b5f0a4c8cd233bf3b6652537a38f65d522  Zellock_0.1.1_amd64.AppImage
```

</div>

</details>

## Questions

<details>
<summary><b>Is it really free?</b></summary>

Yes. Every feature is free, with no ads. Donations are optional and unlock nothing.

</details>

<details>
<summary><b>Do I need an account?</b></summary>

No. Zellock has no account and no server of its own. Sync uses your own cloud account, and only if you turn it on.

</details>

<details>
<summary><b>Is the source code here?</b></summary>

No. This repository only holds the downloads.

</details>

<p align="center"><img src="images/band.webp" alt="" width="100%"></p>

<div align="center">

[Security white paper](docs/WHITEPAPER.md) · [Privacy policy](https://javamohammed.github.io/privacy-zellock.html) · [Support Zellock on Ko-fi](https://ko-fi.com/zellock) · Contact: [atlasia.labs@gmail.com](mailto:atlasia.labs@gmail.com)

© Atlasia Labs. All rights reserved.

</div>
