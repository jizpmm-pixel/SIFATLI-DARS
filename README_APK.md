# Sifatli Dars — Сборка Android APK (`uz.sifatlidars.app`)

В этом проекте всё уже настроено для сборки готового Android `.apk`.

## Вариант 1: Автоматическая сборка APK через GitHub (без Android Studio, 2–3 минуты)

1. Создайте новый репозиторий на [GitHub](https://github.com/new) и загрузите в него все файлы из архива (включая скрытую папку `.github/workflows/build-apk.yml`).
2. Перейдите на вкладку **Actions** в вашем репозитории GitHub.
3. Откройте последний запуск **Build Android APK** (или нажмите **Run workflow**).
4. После завершения сборки (~2 минуты) скачайте готовый файл в разделе **Artifacts → Sifatli-Dars-debug-apk**.
5. Распакуйте `app-debug.apk` и установите на Android-смартфон.

## Вариант 2: Локальная сборка через Android Studio

Требования: Node.js 20+, Java 17, Android Studio (Android SDK).

```bash
npm install
npx cap add android
npx @capacitor/assets generate --android --iconBackgroundColor '#0d7a73' --splashBackgroundColor '#1a2332'
npx cap sync android
cd android && ./gradlew assembleDebug
```

Готовый файл появится по пути:
`android/app/build/outputs/apk/debug/app-debug.apk`

Для релизной подписи откройте проект командой `npx cap open android` и выберите **Build → Generate Signed Bundle / APK** в Android Studio.
