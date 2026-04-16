ТБМ App — Capacitor

Структура

app-tbm/
├── assets/icon.png    # Исходник иконки 1024×1024 (фон НЕ прозрачный!)
├── android/           # Нативный проект (авто-генерация)
├── www/index.html     # Заглушка WebView
├── capacitor.config.json
└── package.json

Быстрые команды
(Все команды npx cap — из корня D:\Projects\app-tbm)

# Иконки: сгенерировать из assets/icon.png
npx @capacitor/assets generate && npx cap sync

# Сборка Debug (тесты)
cd android && .\gradlew.bat assembleDebug
# → android\app\build\outputs\apk\debug\app-debug.apk

# Сборка Release (публикация)
cd android && .\gradlew.bat assembleRelease
# → android\app\build\outputs\apk\release\app-release.apk

# Сборка AAB (Google Play)
cd android && .\gradlew.bat bundleRelease
# → android\app\build\outputs\bundle\release\app-release.aab

# Запуск на устройстве
npx cap run android --device

# Открыть в Android Studio
npx cap open android

 Подпись (Release)

 Создать ключ:
keytool -genkey -v -keystore my-release-key.jks -keyalg RSA -keysize 2048 -validity 10000 -alias tbm-app-key
Создать android/gradle.properties:

MYAPP_RELEASE_STORE_FILE=../my-release-key.jks
MYAPP_RELEASE_KEY_ALIAS=tbm-app-key
MYAPP_RELEASE_STORE_PASSWORD=ваш_пароль
MYAPP_RELEASE_KEY_PASSWORD=ваш_пароль

В android/app/build.gradle добавить в android {}

signingConfigs { release { if (project.hasProperty('MYAPP_RELEASE_STORE_FILE')) { storeFile file(MYAPP_RELEASE_STORE_FILE); storePassword MYAPP_RELEASE_STORE_PASSWORD; keyAlias MYAPP_RELEASE_KEY_ALIAS; keyPassword MYAPP_RELEASE_KEY_PASSWORD } } }
buildTypes { release { signingConfig signingConfigs.release; minifyEnabled false } }

Важно

🔐 Ключ my-release-key.jks не терять! Без него нельзя обновлять приложение в Google Play.
📦 Перед сборкой: npx cap sync (если меняли конфиг или контент).
🧹 Если иконка не обновилась: удалите старое приложение с телефона + .\gradlew.bat clean.
📍 Все команды npx cap — из корня проекта, а не из android/.

🛠 Отладка

adb devices                          # Устройства
adb logcat | findstr "capacitor"   # Логи
adb install -r путь/к/app.apk      # Установка вручную


Для генерации .aab
cd D:\Projects\app-tbm\android
.\gradlew.bat bundleRelease