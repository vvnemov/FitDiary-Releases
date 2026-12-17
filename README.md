# FitDiary Releases

Публичный канал распространения установочных APK приложения FitDiary.

Исходный код приложения находится в приватном репозитории: https://github.com/vvnemov/FitDiary

## Содержимое

- GitHub Releases — подписанные APK и заметки к версиям.
- `latest.json` — метаданные последней стабильной версии для проверки обновлений приложением.

## Формат latest.json

После первой сборки приложение будет получать этот файл по адресу:

`https://raw.githubusercontent.com/vvnemov/FitDiary-Releases/main/latest.json`

Пример структуры (URL APK и контрольная сумма будут заполнены при публикации реального релиза):

```json
{
  "versionName": "1.0.0",
  "versionCode": 1,
  "releaseNotes": "Первая стабильная версия FitDiary.",
  "apkUrl": "https://github.com/vvnemov/FitDiary-Releases/releases/latest",
  "sha256": ""
}
```

Приложение должно сравнивать versionCode с установленной версией. Не загружайте и не устанавливайте APK без проверки SHA-256 и системного подтверждения Android.

## Безопасность

- Не публиковать исходный код, резервные копии тренировок, персональные данные или ключи.
- Не размещать GitHub Personal Access Token внутри APK.
- Публиковать только собранные APK и метаданные релизов.
- APK должны подписываться постоянным release keystore; ключ и пароли хранить только в GitHub Actions Secrets.
- Все обновления должны использовать тот же applicationId и тот же ключ подписи, что и установленная версия.
