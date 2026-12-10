# Composio Connect — Android APK Project

Готовый Android-проект (Kotlin + WebView + OAuth Custom Tabs) для сайта:
**https://dashboard.composio.dev/rawiqa_workspace/~/connect**

- Application ID: `dev.composio.rawiqa.connect`
- Версия: `1.0.0` (code `1`)
- Min SDK: `Android 24` · Target SDK: `35`

## Вариант 1: Получить APK без установки Android Studio (GitHub Actions)

1. Загрузите файлы этого архива в новый репозиторий на GitHub.
2. Откройте вкладку **Actions** -> **Build Android APK** -> **Run workflow**.
3. Через ~2 минуты скачайте готовый `app-debug.apk` из раздела **Artifacts** и установите на телефон.

## Вариант 2: Собрать APK локально

Откройте папку в **Android Studio** и выберите **Build > Build Bundle(s) / APK(s) > Build APK(s)**, либо выполните в терминале (при установленных JDK 17 и Android SDK):

```bash
gradle assembleDebug
```

Готовый файл появится по пути:
`app/build/outputs/apk/debug/app-debug.apk`
