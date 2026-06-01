# Creative Growtopia App

Aplikasi wrapper untuk game **Creative Growtopia Web** yang bisa dijalankan sebagai:
- **Desktop** (Windows `.exe`) via Electron
- **Android** (`.apk`) via Capacitor
- **iOS** — hanya bisa di-build dari macOS + Xcode

Target URL: `https://play.creativeps.eu/creativegrowtopia_web/`

---

## Prasyarat

| Platform | Yang Dibutuhkan |
|----------|----------------|
| Windows  | Node.js v18+   |
| Android  | Node.js v18+, Java JDK 17+, Android Studio |
| iOS      | macOS, Xcode 14+ |

Download Node.js: https://nodejs.org  
Download JDK 17: https://adoptium.net  
Download Android Studio: https://developer.android.com/studio

---

## Instalasi

```bash
npm install
```

---

## Menjalankan di Mode Development

```bash
npm start
```

Membuka jendela Electron yang langsung load URL game.

---

## Build

### Windows (.exe)

```bash
npm run build-windows
```

Output ada di folder `dist/`:
- `Creative Growtopia Setup x.x.x.exe` — installer NSIS
- `Creative Growtopia x.x.x.exe` — portable (tanpa install)

### Android (.apk)

1. Pastikan Android Studio dan JDK 17 sudah terinstall
2. Sync project ke Android:
   ```bash
   npx cap sync android
   npx cap open android
   ```
3. Di Android Studio: **Build → Build Bundle(s)/APK(s) → Build APK(s)**
4. APK ada di `android/app/build/outputs/apk/debug/`

### iOS (.ipa)

> ⚠️ Hanya bisa dilakukan di macOS dengan Xcode terinstall.

```bash
npx cap sync ios
npx cap open ios
```

Lalu build dari Xcode.

---

## Struktur Project

```
CreativeGrowtopiaApp/
├── main.js                    # Entry point Electron
├── package.json               # Konfigurasi & dependencies
├── capacitor.config.json      # Konfigurasi Capacitor
├── public/
│   └── index.html             # Web wrapper untuk mobile
├── assets/
│   ├── icon.ico               # Icon Windows
│   ├── icon.png               # Icon Linux/Android
│   └── icon-512.png           # Icon resolusi tinggi
├── android/                   # Project Android (Capacitor)
└── ios/                       # Project iOS (Capacitor)
```

---

## Teknologi

- [Electron](https://www.electronjs.org/) — desktop wrapper (Windows, Mac, Linux)
- [Capacitor](https://capacitorjs.com/) — mobile wrapper (Android, iOS)
- [electron-builder](https://www.electron.build/) — packaging & installer

---

## Catatan

- iOS **tidak bisa** di-build dari Windows. Butuh Mac.
- Untuk Android, pastikan `JAVA_HOME` dan `ANDROID_HOME` sudah di-set di environment variables.
- File `node_modules/` dan `dist/` tidak perlu di-push ke GitHub (sudah ada di `.gitignore`).
