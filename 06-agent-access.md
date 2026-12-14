# Агентские полномочия HF15

HF15 позволяет зарегистрировать отдельный ключ для приложения или бота. Для каждого ключа задаются разрешённые операции и срок действия. Выданные права можно обновить или отозвать. [Спецификация HF15](https://docs.viz.cx/protocol/operations/agent-access).

- **Протокол и API.** Операция `set_agent_permission` выдаёт и отзывает полномочия. Метод `get_agent_permissions` возвращает действующие разрешения. При проверке подписи нода учитывает аккаунт и тип операции. В тестах проверены замена и отзыв ключа, подписи с обычными полномочиями и допустимые операции с предложениями. [Пакет HF15](https://github.com/VIZ-Blockchain/viz-cpp-node/pull/169), [проверка полномочий](https://github.com/VIZ-Blockchain/viz-cpp-node/pull/174), [регрессионные тесты](https://github.com/VIZ-Blockchain/viz-cpp-node/pull/197).
- **Клиентские библиотеки.** Операция и метод чтения разрешений доступны в JavaScript, PHP и Python SDK. [JavaScript](https://github.com/VIZ-Blockchain/viz-js-lib/commit/03f1f98b5adf602164724554d9d5fb01c1d7ee19), [PHP](https://github.com/VIZ-Blockchain/viz-php-lib/commit/891c21f7c188a401825ed98867c6feb506c43b54), [Python](https://github.com/VIZ-Blockchain/viz-python-lib/commit/b009e50d38872d08e1d114763dc578ad664b8831).
- **Эксплуатация ноды.** Панель ноды и Validator Guard учитывают агентский ключ при проверке полномочий валидатора. [Validator Guard](https://github.com/VIZ-Blockchain/viz-cpp-node/pull/271), [руководство](https://github.com/VIZ-Blockchain/viz-cpp-node/pull/171).

## Pull requests

- **Протокол, API и тесты.** [#167 — реализация агентских полномочий](https://github.com/VIZ-Blockchain/viz-cpp-node/pull/167), [#169 — включение HF15 в основную ветку](https://github.com/VIZ-Blockchain/viz-cpp-node/pull/169), [#171 — документация для кошельков](https://github.com/VIZ-Blockchain/viz-cpp-node/pull/171), [#174 — исправления проверки полномочий](https://github.com/VIZ-Blockchain/viz-cpp-node/pull/174), [#176 — прямые regular-полномочия и операции с предложениями](https://github.com/VIZ-Blockchain/viz-cpp-node/pull/176), [#197 — регрессионные тесты](https://github.com/VIZ-Blockchain/viz-cpp-node/pull/197).
- **Проверки валидатора.** [#269 — тест делегирования validator_update](https://github.com/VIZ-Blockchain/viz-cpp-node/pull/269), [#271 — поддержка в Validator Guard](https://github.com/VIZ-Blockchain/viz-cpp-node/pull/271), [#272 — отображение полномочий в панели ноды](https://github.com/VIZ-Blockchain/viz-cpp-node/pull/272).
- **Python SDK.** [#42 — метод чтения агентских разрешений](https://github.com/VIZ-Blockchain/viz-python-lib/pull/42).

Первичная поддержка агентских разрешений в JS, PHP и Python SDK вошла прямыми коммитами, указанными в разделе о библиотеках.
