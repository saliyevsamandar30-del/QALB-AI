# QALB v1.1 — Android APK + Firebase + Haqiqiy AI Backend

Ushbu paket **QALB** ilovasining Android `.apk` yig‘ish loyihasi (`Capacitor 7` + `GitHub Actions`), **Firebase Authentication + Firestore** sinxronizatsiyasi va **haqiqiy AI API backend** (`backend/server.js`) ni o‘z ichiga oladi.

## Paket tarkibi
- `www/index.html` — QALB ilovasi + `window.QALBCloud` (Firebase Auth/Firestore sinxronizatsiyasi va haqiqiy AI API ulanishi, internet uzilsa yoki kalit kiritilmasa avtomatik lokal rejimga tushadi).
- `backend/server.js` & `backend/package.json` — `GEMINI_API_KEY` ni serverda xavfsiz saqlovchi Node.js + Express backend (`/api/chat` va `/health`).
- `capacitor.config.json` & `package.json` — Capacitor 7 (`uz.qalb.ai`, `QALB`) sozlamalari.
- `.github/workflows/build-apk.yml` — GitHub Actions orqali avtomatik `.apk` yig‘uvchi workflow.

## 1. Firebase Authentication + Firestore ni ulash
1. Firebase Console’da yangi loyiha yarating.
2. **Authentication** -> **Email/Password** usulini yoqing.
3. **Firestore Database** yarating va foydalanuvchi ma’lumotlari (`qalb_users/{uid}`) uchun xavfsizlik qoidalarini sozlang.
4. `www/index.html` ichidagi `window.QALB_CONFIG.firebase` maydoniga o‘z Firebase kalitlaringizni kiriting.

## 2. Haqiqiy AI Backend ni ishga tushirish
1. `backend/` papkasiga kiring:
   ```bash
   cd backend
   npm install
   export GEMINI_API_KEY="sizning_gemini_api_kalitingiz"
   npm start
   ```
2. Serverni Render, Railway, Fly.io yoki VPS’ga joylashtiring va `www/index.html` ichidagi `window.QALB_CONFIG.aiBackend.endpointUrl` manzilini yangilang (`https://.../api/chat`).

## 3. Android APK yig‘ish (GitHub Actions)
1. Loyihani GitHub repository’ga yuklang.
2. **Actions** -> **Build QALB Android APK** ishga tushishini kuting va **Artifacts** bo‘limidan `QALB-debug-apk` ni yuklab oling.
