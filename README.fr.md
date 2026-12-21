<p align="center">
<a href="README.md"><img src="images/lang-en.webp" alt="English" height="36"></a>
<a href="README.ar.md"><img src="images/lang-ar.webp" alt="العربية" height="36"></a>
<a href="README.fr.md"><img src="images/lang-fr-on.webp" alt="Français" height="36"></a>
<a href="README.es.md"><img src="images/lang-es.webp" alt="Español" height="36"></a>
</p>

<p align="center"><img src="images/hero-fr.webp" alt="Zellock : vos secrets, scellés comme un riad. L’application de bureau avec une liste d’identifiants." width="100%"></p>

<div align="center">

**Zellock est un gestionnaire de mots de passe gratuit pour Windows, Linux et Android.**<br>Il garde vos mots de passe, clés d’accès, codes à deux facteurs, cartes et notes dans un coffre chiffré sur votre appareil.

## Télécharger

<a href="https://play.google.com/store/apps/details?id=com.zellock.app"><img src="images/get-android.webp" alt="Android (Google Play)" height="68"></a>
<a href="https://apps.microsoft.com/detail/9NRK923D6XW0"><img src="images/get-msstore.webp" alt="Windows (Microsoft Store)" height="68"></a><br>
<a href="https://github.com/javamohammed/zellock/releases/download/v0.1.1/Zellock_0.1.1_x64-setup.exe"><img src="images/get-windows.webp" alt="Windows (.exe)" height="68"></a>
<a href="https://github.com/javamohammed/zellock/releases/download/v0.1.1/Zellock_0.1.1_amd64.deb"><img src="images/get-deb.webp" alt="Debian / Ubuntu (.deb)" height="68"></a><br>
<a href="https://github.com/javamohammed/zellock/releases/download/v0.1.1/Zellock_0.1.1_x86_64.flatpak"><img src="images/get-flatpak.webp" alt="Linux (Flatpak)" height="68"></a>
<a href="https://github.com/javamohammed/zellock/releases/download/v0.1.1/Zellock_0.1.1_amd64.AppImage"><img src="images/get-appimage.webp" alt="Linux (AppImage)" height="68"></a>

</div>

<p align="center"><img src="images/band.webp" alt="" width="100%"></p>

## Ce qu’il fait

<table>
<tr>
<td width="50%" valign="top"><img src="images/icon-finger.webp" alt="" width="48"><br><b>Remplit à votre place</b><br>Mots de passe, cartes et adresses, dans le navigateur et les applications Android.</td>
<td width="50%" valign="top"><img src="images/icon-key.webp" alt="" width="48"><br><b>Clés d’accès</b><br>Connectez-vous sans mot de passe, dans le navigateur et sur Android 14 ou plus.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="images/icon-clock.webp" alt="" width="48"><br><b>Codes à deux facteurs</b><br>Les codes TOTP à côté du mot de passe, avec lecture des QR codes sur le téléphone.</td>
<td width="50%" valign="top"><img src="images/icon-dice.webp" alt="" width="48"><br><b>Mots de passe forts</b><br>Un nouveau pour chaque site, à la longueur de votre choix.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="images/icon-shield.webp" alt="" width="48"><br><b>Contrôle de sécurité</b><br>Trouve les mots de passe faibles, réutilisés, anciens ou divulgués.</td>
<td width="50%" valign="top"><img src="images/icon-refresh.webp" alt="" width="48"><br><b>Synchronisation chiffrée</b><br>Par votre propre compte Google Drive, Dropbox ou WebDAV. Vous pouvez en connecter plusieurs.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="images/icon-card.webp" alt="" width="48"><br><b>Plus que des identifiants</b><br>Cartes, notes sécurisées, identités, dossiers et champs personnalisés.</td>
<td width="50%" valign="top"><img src="images/icon-upload.webp" alt="" width="48"><br><b>Vos données vous suivent</b><br>Import depuis Chrome, Bitwarden, KeePass ou CSV. Export à tout moment.</td>
</tr>
</table>

## Dans votre navigateur

L’extension fonctionne avec l’application Zellock du même ordinateur. Installez-la sur **[Google Chrome](https://chromewebstore.google.com/detail/feccemabnemklmciomfphkpjcofeolik)** ou **[Microsoft Edge](https://microsoftedge.microsoft.com/addons/detail/cnpjccpkpcifmkmbagkipijjcmmajacb)**. Elle est en cours d’examen sur la boutique Firefox.

<p align="center"><img src="images/browser-fr.webp" alt="L’extension : coffre, code à deux facteurs et générateur de mots de passe." width="100%"></p>

## Sur votre téléphone

L’application Android s’ouvre avec votre empreinte et se synchronise avec votre ordinateur. Elle est disponible sur [Google Play](https://play.google.com/store/apps/details?id=com.zellock.app).

<p align="center"><img src="images/phone.webp" alt="L’application Android : ouverture par empreinte, réglages, synchronisation et contrôle de sécurité." width="100%"></p>

## Comment votre coffre est protégé

<table>
<tr><td><b>Chiffrement</b></td><td>XChaCha20-Poly1305, avec une clé distincte pour chaque élément</td></tr>
<tr><td><b>Mot de passe principal</b></td><td>Transformé en clé par Argon2id. Il ne quitte jamais votre appareil</td></tr>
<tr><td><b>Synchronisation</b></td><td>Votre cloud ne stocke que des fichiers chiffrés. Ni le cloud ni le développeur ne peuvent les lire</td></tr>
<tr><td><b>Recherche de fuites</b></td><td>Seuls les 5 premiers caractères d’une empreinte SHA-1 sont envoyés, jamais le mot de passe</td></tr>
<tr><td><b>Ouverture</b></td><td>Empreinte sur Android, Windows Hello sur Windows, et verrouillage automatique</td></tr>
</table>

> [!IMPORTANT]
> Si vous oubliez votre mot de passe principal, personne ne peut le retrouver. Créez une clé de récupération dans les réglages et gardez-la en lieu sûr.

<p align="center"><img src="images/band.webp" alt="" width="100%"></p>

## Pour commencer

1. **Installez** Zellock avec le fichier de votre système.
2. **Créez votre coffre** avec un long mot de passe principal, utilisé nulle part ailleurs.
3. **Importez** vos mots de passe depuis votre navigateur ou votre ancien gestionnaire.
4. **Connectez l’extension** : cliquez sur son bouton, choisissez la connexion, puis acceptez dans Zellock.

La version du Microsoft Store se met à jour toute seule. Le programme d’installation n’est pas encore signé, donc Windows peut afficher un avertissement SmartScreen. Comparez le fichier avec l’empreinte SHA-256 ci-dessous.

La version Flatpak ne peut pas se connecter à l’extension. Sur Debian, Ubuntu ou Mint, utilisez pour cela le fichier `.deb`.

<details>
<summary><b>Commandes Linux</b></summary>

<div dir="ltr">

```
sudo apt install ./Zellock_0.1.1_amd64.deb
flatpak install --user ./Zellock_0.1.1_x86_64.flatpak
chmod +x Zellock_0.1.1_amd64.AppImage && ./Zellock_0.1.1_amd64.AppImage
```

</div>

</details>

<details>
<summary><b>Vérifier le fichier (SHA-256)</b></summary>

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
<summary><b>Est-ce vraiment gratuit ?</b></summary>

Oui. Toutes les fonctions sont gratuites et sans publicité. Les dons sont facultatifs et ne débloquent rien.

</details>

<details>
<summary><b>Faut-il un compte ?</b></summary>

Non. Zellock n’a ni compte ni serveur. La synchronisation utilise votre propre cloud, et seulement si vous l’activez.

</details>

<details>
<summary><b>Le code source est-il ici ?</b></summary>

Non. Ce dépôt ne contient que les téléchargements.

</details>

<p align="center"><img src="images/band.webp" alt="" width="100%"></p>

<div align="center">

[Livre blanc de sécurité (anglais)](docs/WHITEPAPER.md) · [Politique de confidentialité](https://javamohammed.github.io/privacy-zellock.html) · [Soutenir Zellock sur Ko-fi](https://ko-fi.com/zellock) · Contact : [atlasia.labs@gmail.com](mailto:atlasia.labs@gmail.com)

© Atlasia Labs. Tous droits réservés.

</div>
