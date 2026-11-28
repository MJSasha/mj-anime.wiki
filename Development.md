## Сборка

Flutter **3.50.0** / Dart **3.14.0**, JDK **21**, Android SDK **36**, Build Tools **36.0.0**. Зависимости закреплены в `pubspec.lock`, локальный fork видеоплагина — в `packages/`.

```sh
flutter pub get --enforce-lockfile
make check
make native-test
make build
```

Если Flutter вне PATH, задайте `FLUTTER_SDK`. `make check` — офлайн-проверки без устройства и аккаунта. Для обновления существующей установки необходим её прежний приватный ключ `.signing/`; новый ключ не подходит. Проверенные APK и метаданные появляются в `dist/`.

Push и PR запускают Checks. Тег `v<версия>` запускает повторные проверки и подписанный выпуск APK с SHA-256 и `update.json`. Правила подписи и секреты описаны в [RELEASING](https://github.com/MJSasha/mj-anime/blob/main/docs/RELEASING.md).

## Документация

- [Инструкции агентам](https://github.com/MJSasha/mj-anime/blob/main/AGENTS.md), [архитектура](https://github.com/MJSasha/mj-anime/blob/main/docs/ARCHITECTURE.md), [вклад](https://github.com/MJSasha/mj-anime/blob/main/CONTRIBUTING.md)
- [Тесты и проверка APK](https://github.com/MJSasha/mj-anime/blob/main/docs/TESTING.md), [выпуск](https://github.com/MJSasha/mj-anime/blob/main/docs/RELEASING.md), [изменения](https://github.com/MJSasha/mj-anime/blob/main/CHANGELOG.md)
- [Статус и ограничения](https://github.com/MJSasha/mj-anime/blob/main/STATUS.md), [восстановление платформы](https://github.com/MJSasha/mj-anime/blob/main/docs/ANDROID-RECOVERY.md)
- [Дизайн семейства MJ](https://github.com/MJSasha/mj-anime/blob/main/docs/MJANIME-DESIGN.md), [разработка](https://github.com/MJSasha/mj-anime/blob/main/docs/DEVELOPMENT.md)

Ключи подписи, токены, аккаунты, APK и кеши не хранятся в Git.
