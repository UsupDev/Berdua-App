# Panduan Build Android APK Berdua v1.1.0

## 1. Install Dependensi Baru & Sync (VS Code Terminal)

```powershell
npm install --legacy-peer-deps
npm install qrcode.react jsqr @capacitor/push-notifications @capacitor/local-notifications --legacy-peer-deps
npm run build
npx cap sync android
```

## 2. Pasang Ikon & Layar Splash Asli Android (Launcher & Boot Splash)

Aset gambar sudah dibuat otomatis di:
- `src/assets/images/berdua_app_icon_1798381516014.jpg` (dan `public/berdua-icon.jpg`)
- `src/assets/images/berdua_splash_screen_1798381517519.jpg` (dan `public/berdua-splash.jpg`)

Untuk memasangnya sebagai **ikon aplikasi & splash native Android**, jalankan di VS Code:
```powershell
npm install -D @capacitor/assets --legacy-peer-deps
mkdir resources
copy src\assets\images\berdua_app_icon_1798381516014.jpg resources\icon.jpg
copy src\assets\images\berdua_splash_screen_1798381517519.jpg resources\splash.jpg
npx capacitor-assets generate --android
npx cap sync android
```
*(Jika `capacitor-assets` meminta PNG, cukup save-as kedua file menjadi `resources/icon.png` dan `resources/splash.png` lalu jalankan ulang perintah `npx capacitor-assets generate --android`.)*

## 3. Izin Android untuk QR Scan & Notifikasi (`android/app/src/main/AndroidManifest.xml`)

Tambahkan izin ini tepat di dalam `<manifest>` (sebelum tag `<application>`):

```xml
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
<uses-permission android:name="android.permission.VIBRATE" />
<uses-feature android:name="android.hardware.camera" android:required="false" />
```

## 4. Perbaikan Notifikasi (Foreground & Saat Tertutup Penuh)

Bug notifikasi tidak muncul di v1.1.0 sebelumnya disebabkan oleh `smallIcon: 'ic_stat_icon_config_sample'` (file drawable tidak ada di proyek Android sehingga gagal diam-diam) dan belum ada penerus `pushNotificationReceived`. Keduanya **sudah diperbaiki** di `src/lib/notifications.ts`, ditambah popup toast animasi di dalam aplikasi.

Untuk notifikasi tetap masuk saat **APK ditutup penuh (force-closed / killed)**, token FCM perangkat sudah disimpan otomatis ke Firestore `pushTokens/{uid}` — tinggal deploy pemicu **Firebase Cloud Function** di bawah ini (memerlukan paket Blaze Firebase):

```js
const { onDocumentCreated } = require('firebase-functions/v2/firestore');
const admin = require('firebase-admin');
admin.initializeApp();

const db = admin.firestore();
const DB_ID = 'ai-studio-dualsynccouplesp-d20fe687-16c0-4687-af9a-c30a1981fd45';

async function sendToUser(uid, title, body) {
  const tokenSnap = await db.doc(`pushTokens/${uid}`).get();
  if (!tokenSnap.exists) return;
  const token = tokenSnap.data().token;
  if (!token) return;

  await admin.messaging().send({
    token,
    notification: { title, body },
    android: {
      priority: 'high',
      notification: { channelId: 'berdua_alerts', sound: 'default' },
    },
  });
}

exports.onPairRequestCreated = onDocumentCreated(
  { document: 'pairRequests/{reqId}', database: DB_ID },
  async (event) => {
    const data = event.data?.data();
    if (!data || data.status !== 'pending') return;
    await sendToUser(
      data.toUid,
      'Permintaan Penautan Berdua',
      `${data.fromName} ingin terhubung denganmu.`
    );
  }
);

exports.onPingCreated = onDocumentCreated(
  { document: 'couples/{coupleId}/pings/{pingId}', database: DB_ID },
  async (event) => {
    const data = event.data?.data();
    if (!data) return;
    const coupleSnap = await db.doc(`couples/${event.params.coupleId}`).get();
    const targetUid = coupleSnap.data()?.memberUids?.find((id) => id !== data.senderUid);
    if (!targetUid) return;
    await sendToUser(targetUid, 'Ping Kangen Masuk', data.message);
  }
);

exports.onMessageCreated = onDocumentCreated(
  { document: 'couples/{coupleId}/messages/{msgId}', database: DB_ID },
  async (event) => {
    const data = event.data?.data();
    if (!data) return;
    const coupleSnap = await db.doc(`couples/${event.params.coupleId}`).get();
    const targetUid = coupleSnap.data()?.memberUids?.find((id) => id !== data.senderUid);
    if (!targetUid) return;
    const preview = data.type === 'image' ? (data.text || 'Mengirim foto 24 jam') : data.text;
    await sendToUser(targetUid, 'Pesan Baru di Berdua', preview);
  }
);
```

## 5. Rebuild APK Android

```powershell
npm run build
npx cap sync android
npx cap open android
```

Di Android Studio: **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
