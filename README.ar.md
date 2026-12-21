<div dir="rtl">

<p align="center">
<a href="README.md"><img src="images/lang-en.webp" alt="English" height="36"></a>
<a href="README.ar.md"><img src="images/lang-ar-on.webp" alt="العربية" height="36"></a>
<a href="README.fr.md"><img src="images/lang-fr.webp" alt="Français" height="36"></a>
<a href="README.es.md"><img src="images/lang-es.webp" alt="Español" height="36"></a>
</p>

<p align="center"><img src="images/hero-ar.webp" alt="Zellock: أسرارك محفوظة كأنها في رياض مغلق. تطبيق الحاسوب مع قائمة الحسابات." width="100%"></p>

<div align="center">

**‏Zellock مدير كلمات مرور مجاني لأنظمة Windows وLinux وAndroid.**<br>يحفظ كلمات مرورك ومفاتيح المرور ورموز التحقق وبطاقاتك وملاحظاتك في خزينة مشفرة على جهازك.

## التحميل

<a href="https://play.google.com/store/apps/details?id=com.zellock.app"><img src="images/get-android.webp" alt="Android (Google Play)" height="68"></a>
<a href="https://apps.microsoft.com/detail/9NRK923D6XW0"><img src="images/get-msstore.webp" alt="Windows (Microsoft Store)" height="68"></a><br>
<a href="https://github.com/javamohammed/zellock/releases/download/v0.1.1/Zellock_0.1.1_x64-setup.exe"><img src="images/get-windows.webp" alt="Windows (.exe)" height="68"></a>
<a href="https://github.com/javamohammed/zellock/releases/download/v0.1.1/Zellock_0.1.1_amd64.deb"><img src="images/get-deb.webp" alt="Debian / Ubuntu (.deb)" height="68"></a><br>
<a href="https://github.com/javamohammed/zellock/releases/download/v0.1.1/Zellock_0.1.1_x86_64.flatpak"><img src="images/get-flatpak.webp" alt="Linux (Flatpak)" height="68"></a>
<a href="https://github.com/javamohammed/zellock/releases/download/v0.1.1/Zellock_0.1.1_amd64.AppImage"><img src="images/get-appimage.webp" alt="Linux (AppImage)" height="68"></a>

</div>

<p align="center"><img src="images/band.webp" alt="" width="100%"></p>

## ماذا يفعل؟

<table>
<tr>
<td width="50%" valign="top"><img src="images/icon-finger.webp" alt="" width="48"><br><b>يملأ عنك</b><br>كلمات المرور والبطاقات والعناوين، في المتصفح وفي تطبيقات Android.</td>
<td width="50%" valign="top"><img src="images/icon-key.webp" alt="" width="48"><br><b>مفاتيح المرور</b><br>ادخل دون كلمة مرور، في المتصفح وعلى Android 14 وما بعده.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="images/icon-clock.webp" alt="" width="48"><br><b>رموز التحقق بخطوتين</b><br>رموز TOTP بجانب كلمة المرور، مع مسح رمز QR بالهاتف.</td>
<td width="50%" valign="top"><img src="images/icon-dice.webp" alt="" width="48"><br><b>كلمات مرور قوية</b><br>كلمة جديدة لكل موقع، بالطول الذي تختاره.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="images/icon-shield.webp" alt="" width="48"><br><b>فحص الأمان</b><br>يكشف كلمات المرور الضعيفة والمكررة والقديمة والمسربة.</td>
<td width="50%" valign="top"><img src="images/icon-refresh.webp" alt="" width="48"><br><b>مزامنة مشفرة</b><br>عبر حسابك أنت في Google Drive أو Dropbox أو WebDAV، ويمكنك ربط أكثر من واحد.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="images/icon-card.webp" alt="" width="48"><br><b>أكثر من الحسابات</b><br>بطاقات وملاحظات آمنة وهويات ومجلدات وحقول إضافية.</td>
<td width="50%" valign="top"><img src="images/icon-upload.webp" alt="" width="48"><br><b>بياناتك ملكك</b><br>استورد من Chrome وBitwarden وKeePass وCSV، وصدّر في أي وقت.</td>
</tr>
</table>

## في متصفحك

تعمل الإضافة مع تطبيق Zellock على الحاسوب نفسه. ثبّتها على **[Google Chrome](https://chromewebstore.google.com/detail/feccemabnemklmciomfphkpjcofeolik)** أو **[Microsoft Edge](https://microsoftedge.microsoft.com/addons/detail/cnpjccpkpcifmkmbagkipijjcmmajacb)**، وهي قيد المراجعة في متجر Firefox.

<p align="center"><img src="images/browser-ar.webp" alt="إضافة المتصفح: الخزينة ورمز التحقق ومولّد كلمات المرور." width="100%"></p>

## على هاتفك

يفتح تطبيق Android ببصمتك ويتزامن مع حاسوبك، وتجده على [Google Play](https://play.google.com/store/apps/details?id=com.zellock.app).

<p align="center"><img src="images/phone.webp" alt="تطبيق Android: الفتح بالبصمة والإعدادات والمزامنة وفحص الأمان." width="100%"></p>

## كيف نحمي خزينتك؟

<table>
<tr><td><b>التشفير</b></td><td>XChaCha20-Poly1305 مع مفتاح مستقل لكل بطاقة</td></tr>
<tr><td><b>كلمة المرور الرئيسية</b></td><td>تتحول إلى مفتاح بواسطة Argon2id، ولا تغادر جهازك أبداً</td></tr>
<tr><td><b>المزامنة</b></td><td>لا تحفظ سحابتك إلا ملفات مشفرة، ولا يستطيع مزود السحابة ولا المطور قراءتها</td></tr>
<tr><td><b>فحص التسريبات</b></td><td>تُرسل أول 5 أحرف فقط من بصمة SHA-1، ولا تُرسل كلمة المرور أبداً</td></tr>
<tr><td><b>الفتح</b></td><td>البصمة على Android، وWindows Hello على Windows، مع قفل تلقائي</td></tr>
</table>

> **مهم:** إن نسيت كلمة المرور الرئيسية فلا يستطيع أحد استرجاعها. أنشئ مفتاح استرداد من الإعدادات واحفظه في مكان آمن.

<p align="center"><img src="images/band.webp" alt="" width="100%"></p>

## كيف تبدأ؟

1. **ثبّت** Zellock بالملف المناسب لنظامك.
2. **أنشئ خزينتك** بكلمة مرور رئيسية طويلة لا تستعملها في أي مكان آخر.
3. **استورد** كلمات مرورك من متصفحك أو من مديرك القديم إن وُجدت.
4. **اربط الإضافة**: اضغط زرها في شريط المتصفح، واختر الربط، ثم وافق في Zellock.

نسخة Microsoft Store تتحدث تلقائياً. أما ملف التثبيت فغير موقّع بشهادة حتى الآن، لذلك قد يُظهر Windows تحذير SmartScreen. قارن الملف ببصمة SHA-256 أدناه.

نسخة Flatpak لا تستطيع الاتصال بإضافة المتصفح. على Debian وUbuntu وMint استعمل ملف `.deb` لذلك.

<details>
<summary><b>أوامر Linux</b></summary>

<div dir="ltr">

```
sudo apt install ./Zellock_0.1.1_amd64.deb
flatpak install --user ./Zellock_0.1.1_x86_64.flatpak
chmod +x Zellock_0.1.1_amd64.AppImage && ./Zellock_0.1.1_amd64.AppImage
```

</div>

</details>

<details>
<summary><b>تحقق من الملف (SHA-256)</b></summary>

<div dir="ltr">

```
310332432dee095803f7233885fb1b25f344ff41278af62065985cbf36d0bb17  Zellock_0.1.1_x64-setup.exe
b6d2c8137c71f41ad2e9e316cccc6eea5b8bc0324fc32cf183f3111dc46766b7  Zellock_0.1.1_amd64.deb
35ff6e89028901a8c953ce17642b2e70bfc8287a69c025ca647358efb9dac438  Zellock_0.1.1_x86_64.flatpak
75c162359feedd86ef706ad181a176b5f0a4c8cd233bf3b6652537a38f65d522  Zellock_0.1.1_amd64.AppImage
```

</div>

</details>

## أسئلة

<details>
<summary><b>هل هو مجاني حقاً؟</b></summary>

نعم. كل المزايا مجانية وبلا إعلانات. التبرع اختياري ولا يفتح أي ميزة.

</details>

<details>
<summary><b>هل أحتاج إلى حساب؟</b></summary>

لا. ليس لـ Zellock حساب ولا خادم خاص به. تستعمل المزامنة حسابك السحابي أنت، وفقط إن فعّلتها.

</details>

<details>
<summary><b>هل الكود المصدري هنا؟</b></summary>

لا. هذا المستودع لملفات التحميل فقط.

</details>

<p align="center"><img src="images/band.webp" alt="" width="100%"></p>

<div align="center">

[الورقة التقنية للأمان](docs/WHITEPAPER.ar.md) · [سياسة الخصوصية](https://javamohammed.github.io/privacy-zellock.html) · [ادعم Zellock على Ko-fi](https://ko-fi.com/zellock) · للتواصل: [atlasia.labs@gmail.com](mailto:atlasia.labs@gmail.com)

‏جميع الحقوق محفوظة © Atlasia Labs

</div>

</div>
