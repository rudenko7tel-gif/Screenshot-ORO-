# Сборка — Screenshot ORO

## Как собирается сейчас (по коду, 11.12.2026)

- applicationId: `oro.screenshot`
- versionName: `0.0003`, versionCode: `3`
- minSdk: `28`, targetSdk: `30`
- Файл сборки: `app/build.gradle`
- Ветки в репозитории: builds, main
- Workflow GitHub Actions: `build.yml`
- Product Flavors: нет
- R8 (minify): не задан явно

Команды сборки в workflow:
- `gradle assembleDebug`

## Варианты по стандарту ORO Apps (§2–§7)

| Ветка | Формат | Монитор | Оплата | Состояние |
|---|---|---|---|---|
| test | APK | да | локальная тестовая | нет ветки |
| google-play-test | AAB | да | Google Play Billing | нет ветки |
| google-play | AAB | нет | Google Play Billing | нет ветки |
| aptoide | APK | нет | Aptoide Billing | нет ветки |

Ключи подписи и пароли не описываются в этом файле (§15).
