# Персональная нода VIZ для Windows

Комплект Windows x64 включает ноду, консольный кошелёк, скрипты запуска, конфигурацию и инструкцию. Готовая конфигурация получает снапшот от доверенных узлов и поднимает локальный RPC. В комплекте есть автономные копии Forecaster и Web VIZ Wallet с подключением к своей ноде. [Состав комплекта](https://github.com/VIZ-Blockchain/viz-cpp-node/commit/c27de9a1fb4d4db7419573807c560980fdcef577), [инструкция запуска](https://github.com/VIZ-Blockchain/viz-cpp-node/blob/0a10364600864d3c97e6cba3e19827991017dea4/contrib/windows/README.md).

- **Лаунчер.** Нода сворачивается в системный трей. Из меню можно открыть консоль, корректно остановить ноду и включить автозапуск. Лаунчер доступен отдельным исполняемым файлом. [Реализация лаунчера](https://github.com/VIZ-Blockchain/viz-cpp-node/pull/158).
- **Сборка и выпуск.** Исправлены сбои Windows-сборки после изменений консенсуса и веб-сервера. Добавлена публикация предрелизов по коммитам. [Исправления сборки](https://github.com/VIZ-Blockchain/viz-cpp-node/pull/235), [исправления веб-сервера](https://github.com/VIZ-Blockchain/viz-cpp-node/pull/288), [публикация предрелизов](https://github.com/VIZ-Blockchain/viz-cpp-node/pull/309).
- **Предрелиз.** Опубликован архив комплекта и отдельные исполняемые файлы. Сборка проверяет состав архива. [Windows-предрелиз](https://github.com/VIZ-Blockchain/viz-cpp-node/releases/tag/win-0a10364), [прогон Windows CI](https://github.com/VIZ-Blockchain/viz-cpp-node/actions/runs/48803489242).

## Pull requests

- **Лаунчер и Windows CI.** [#133 — поиск зависимостей Boost и правила выпуска](https://github.com/VIZ-Blockchain/viz-cpp-node/pull/133), [#158 — лаунчер в трее](https://github.com/VIZ-Blockchain/viz-cpp-node/pull/158), [#159 — значок VIZ](https://github.com/VIZ-Blockchain/viz-cpp-node/pull/159), [#207 — кэш объектов сборки](https://github.com/VIZ-Blockchain/viz-cpp-node/pull/207), [#235 — исправление сборки с Win32-заголовками](https://github.com/VIZ-Blockchain/viz-cpp-node/pull/235), [#288 — совместимость веб-сервера с Windows](https://github.com/VIZ-Blockchain/viz-cpp-node/pull/288), [#309 — Windows-предрелизы по коммитам](https://github.com/VIZ-Blockchain/viz-cpp-node/pull/309).
- **Комплектация.** [#124 — в составе HF14 вошёл коммит сборки персонального комплекта](https://github.com/VIZ-Blockchain/viz-cpp-node/pull/124).
