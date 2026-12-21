# Zellock security white paper

Version 1.0, December 2026. Vault format 1. It describes Zellock 1.0.1 for Android, 0.1.1 for Windows and Linux, 1.0.2.0 from the Microsoft Store, and the browser extension 0.1.0.

This paper describes how Zellock protects a vault: which keys exist, what is encrypted, what a cloud provider can see, and where the protection ends. It was written from the source code of the Android, Windows and Linux apps and the browser extension.

**Zellock has not been audited by an independent party.** The paper is here so that its design can be examined. To report a problem, write to atlasia.labs@gmail.com.

## 1. Principles

- **The vault lives on your devices.** There is no Zellock account and no Zellock server.
- **Clouds store only encrypted or authenticated files.** Sync uses your own Google Drive, Dropbox or WebDAV server.
- **The master password is never stored or sent.**
- **One core for every app.** Key derivation, encryption, storage, sync merging, one-time codes and passkey signatures are in a single Rust library. It contains no `unsafe` code of its own and uses existing cryptographic libraries, mainly from the RustCrypto project.

## 2. Algorithms

| Purpose | Algorithm |
|---|---|
| Master password to key | Argon2id, version 0x13 |
| Sub-keys | HKDF-SHA256 |
| Encryption | XChaCha20-Poly1305, 256-bit key, random 192-bit nonce |
| Authentication of sync files | HMAC-SHA256 |
| Passkeys | ECDSA P-256 with SHA-256 (ES256) |
| One-time codes | TOTP (RFC 6238) with SHA-1, SHA-256 or SHA-512 |
| Randomness | The operating system's generator |

## 3. Keys

```
master password --NFKC, Argon2id(salt)--> MPK --HKDF--> KEK  --wraps--> VK
recovery key (256 random bits) ----------HKDF--> RKEK --wraps--> VK
device key DK (256 random bits, behind biometrics) ---wraps--> VK

VK (vault key, 256 random bits)
 |-- HKDF "keyvra/v1/item-wrap" --> IWK --wraps--> one random key per item (IK)
 '-- HKDF "keyvra/v1/manifest"  --> MK, authenticates sync files

IK --encrypts--> the item (CBOR)
```

Labels begin with `keyvra`, the app's former name. They are part of the vault format and do not change.

### 3.1 Master password

The password is normalised to Unicode NFKC, so that the same password typed on another keyboard gives the same key. Argon2id then runs with a random 16-byte salt.

| Parameter | Minimum | Default behaviour |
|---|---|---|
| Memory | 64 MiB | Doubled, up to 256 MiB, until the derivation takes about one second |
| Passes | 3 | Increased after memory, if it is still too fast |
| Parallelism | 1 | 1 |

The parameters are stored with the vault. Every app refuses parameters below the minimum, so a changed vault file cannot make the password cheaper to guess.

A new master password must reach level 2 of 4 on Zellock's strength estimate, about 40 bits. The estimate looks at length, character types, repetition and simple sequences. It does not use a dictionary, so it can overrate a common phrase.

### 3.2 Vault key

The vault key is random and is stored only in wrapped form. Changing the master password wraps the same vault key again with a new salt. Items are not encrypted again.

**Consequence:** someone who holds an old copy of the vault and knows the old master password can still open that old copy after the password is changed.

### 3.3 Recovery key

A recovery key is made with the vault: 32 random bytes shown once as 52 Base32 characters. Zellock does not store it. It can be replaced or removed at any time. Without it, a forgotten master password cannot be recovered by anyone.

### 3.4 Biometric unlock

Biometric unlock uses a random device key that stays on the device and is never uploaded.

- **Android:** the device key is encrypted with an AES-256-GCM key in the Android Keystore, in StrongBox where the phone has it. Each use needs a strong biometric check. Enrolling a new fingerprint or face destroys the key.
- **Windows:** Windows Hello signs a random challenge with its own RSA key. The signature, passed through HKDF-SHA256, gives the key that encrypts the device key. The file is also protected with DPAPI for the Windows user.
- **Linux:** not available. Fingerprint readers there answer yes or no and do not protect a key.

The master password is asked again after a time the user chooses (7 days by default) and after a restart. If the user chooses "never", neither rule applies.

## 4. Encryption

Everything encrypted has the same form:

```
version (1) | algorithm (1) | nonce (24) | ciphertext and tag (16)
```

The two header bytes and the following context are authenticated with the data, so a valid ciphertext cannot be used in another place:

| Data | Context |
|---|---|
| Vault key | vault id, kind of unlock (password, recovery, device) |
| Item key | vault id, item id |
| Item | vault id, item id, item version, format version |

An item is encrypted as a whole: title, user name, password, addresses of websites, notes, one-time code secret, passkeys, previous passwords, folder and extra fields.

## 5. Storage on the device

The vault is an SQLite database. The following can be read without a key:

- random vault and item ids;
- Argon2id parameters and salt;
- version number, time of last change and deleted state of each item;
- sync state, number of failed unlocks and unlock settings.

SQLite is told to overwrite deleted content. Flash storage may still keep old blocks, which are encrypted.

Search runs in memory. No readable index is written.

**Erase after failed attempts** is optional (3 to 50). It stops guessing in the app. It does not stop someone who has copied the files: only the master password and Argon2id protect a copy.

## 6. Sync

Sync is optional and goes directly from the device to the user's own Google Drive (only Zellock's hidden application folder), Dropbox (only Zellock's folder) or WebDAV server (HTTPS only). Several can be used at once.

### 6.1 Files

| File | Content | Protection |
|---|---|---|
| `keyvra-vault.kv` | Salt, Argon2id parameters, wrapped vault keys | HMAC with MK |
| `keyvra-manifest.kv` | For each item: clock, deleted or not, SHA-256 of its file. A counter for the whole vault | HMAC with MK |
| `keyvra-item-<id>.kv` | One item: id, version, clock, deleted or not, wrapped key, ciphertext | Listed by hash in the manifest. Content encrypted and authenticated |

### 6.2 What a device accepts

- A manifest with a wrong HMAC, or with a counter lower than the last one this device saw in that cloud, stops the sync.
- An item file is accepted only if its hash, clock and deleted state are the ones in the manifest, and it decrypts. Otherwise the device keeps its own copy, does not upload its version of that item, and checks again at the next sync. The other items continue to sync.
- Items are uploaded before the manifest that lists them.

**Earlier versions.** Apps released before this check (Android 1.0.0, Windows and Linux 0.1.0, Microsoft Store 1.0.1.0) accepted an item file without comparing it with the manifest. Someone in control of the cloud account could put back an old version of an item, mark it as deleted, or replace it with a damaged one, for items the device had not yet received. They could not read anything. These apps also leave hashes out when they write the manifest. Until the next sync by an updated app adds them again, an updated device checks only the clock, the deleted state and the decryption of those items, so an old version of an item could still be put back. Every device should be updated.

### 6.3 Merging

Each device keeps, encrypted, the version of each item last agreed with each cloud. If two devices changed different fields of an item, both changes are kept. If they changed the same field, the later change wins, and a password that loses is kept in the item's history (up to 10). An item edited on one device and deleted on another is kept.

### 6.4 What the cloud provider can see

- that the account uses Zellock;
- the number of items, the approximate size of each, and when each was changed or deleted;
- the salt, the Argon2id parameters and the wrapped vault key, with which it can try to guess the master password offline. The strength of the master password and the cost of Argon2id are the only protection against this.

It can also delete files or refuse to serve them. Each device keeps its full copy.

### 6.5 A new device

A new device downloads the vault file and unlocks it with the master password. It has never seen this cloud before, so it **cannot detect that the whole folder was put back to an older state**.

## 7. While the vault is open

The vault key and derived keys stay in Rust memory and are overwritten when the vault is locked. The same is done for decrypted items inside the core.

What is shown on screen passes through React Native on Android and a WebView on Windows and Linux. Memory there is managed by a garbage collector and **cannot be reliably wiped**. Zellock never gives these layers the keys.

- **Lock:** on Android, by default as soon as the app leaves the screen. If the user chooses a delay, it is checked when the app is opened again, and the keys stay in memory until then. On computers, after 5 minutes without use by default, when the session is locked and after sleep.
- **Clipboard:** on computers, cleared after 30 seconds by default if it has not changed, and kept out of the Windows clipboard history. On Android the same delay applies and copied text is marked as sensitive, which hides it from the system's preview. Android does not let an app read the clipboard in the background, so if another app is in use when the delay ends, the clipboard is cleared whatever it holds, possibly some seconds late. Android 1.0.0 could leave a copied password there until Zellock was opened again.
- **Screenshots:** blocked by default on Android and Windows. Not possible on Linux.

## 8. Filling and passkeys

**Websites** are matched by registered domain, using the Public Suffix List. The page cannot see the list of accounts, and nothing is filled without a real action by the user.

**Browser extension.** The extension holds neither the vault nor its keys. It asks the desktop app through the browser's native messaging. Both ends check that the other is the Zellock program. Each browser must be accepted once in the app's window. The extension cannot export or erase the vault, change the master password, or reach the clouds.

**Passkeys.** Private keys are created and used in the Rust core and stored in encrypted items. They sync with the vault, and Zellock reports them to websites as able to be backed up. On Android, the caller is checked before a passkey is used: a browser against Google's list of trusted browsers, any other app against the website's Digital Asset Links file. On computers, the app checks that the website may use the passkey's domain and builds the signed client data itself. "User verified" is reported only after a biometric check or the master password.

## 9. Breached passwords

The check uses Have I Been Pwned. Only the first 5 characters of a password's SHA-1 hash are sent, and the answer is compared on the device. Padding is requested so that the size of the answer says less. It runs only when the user asks for it.

## 10. Other connections

Apart from the user's clouds and the breach check, the apps connect to:

- **Websites' icons (Android).** On by default: the phone asks each saved website for its icon. The website and the network can then see that this address is interested in it. It can be turned off in the settings.
- **Passkey checks (Android).** Google's list of trusted browsers, once a week at most when passkeys are used, and the Digital Asset Links file of the website concerned.

There are no analytics and no advertising.

## 11. What is not protected

- **A compromised device.** Malware running as the user, or with root rights, while the vault is open can read what the user can read, or record the master password.
- **A weak master password.** Argon2id makes each guess expensive. It does not make a guessable password safe.
- **A filled password.** Once filled, it belongs to the page.
- **A CSV export.** It is not encrypted. Zellock asks for the master password before writing it.
- **Patterns visible to the cloud provider**, listed in section 6.
- **A forgotten master password** without a recovery key.

## 12. Open points

- No independent audit yet.
- Builds cannot yet be reproduced by others.
- The vault key cannot yet be replaced (section 3.2).
- The strength estimate has no dictionary (section 3.1).
