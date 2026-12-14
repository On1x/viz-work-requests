# Vizonator

Vizonator — браузерное расширение для работы сайтов с аккаунтами VIZ. В расширении добавлены шифрование сообщений, поддержка новых операций и агентский доступ. [Релиз v0.82](https://github.com/VIZ-Blockchain/vizonator/releases/tag/v0.82).

- **Шифрование сообщений.** Расширение использует memo-ключи для вычисления общего секрета через ECDH и шифрует данные AES-GCM. В окне подтверждения для переводов и наград можно включить шифрование, если сайт передал этот выбор пользователю. [API шифрования и тесты](https://github.com/VIZ-Blockchain/vizonator/commit/04fb13e593d14b9675313664a9ea704d829815fb), [шифрование memo в окне подтверждения](https://github.com/VIZ-Blockchain/vizonator/commit/72a09659ce6e7cbd20c8d5eb71289a603f858dc3).
- **Поддержка приложений.** Расширение переведено на Manifest V3. Добавлены операции рынков прогнозов, проверка типов полей и запрос подписи данных с подтверждением. [Manifest V3](https://github.com/VIZ-Blockchain/vizonator/commit/a9ee42ace38cd313f2e4c5b6308cfff3b4254191), [операции рынков](https://github.com/VIZ-Blockchain/vizonator/commit/d68a98bfe913f99967ec2cde175dbea10cc98d4b), [проверка полей](https://github.com/VIZ-Blockchain/vizonator/commit/0e64e3ad152773dfc0f5bf395e8ef9f0918d3011), [подпись данных](https://github.com/VIZ-Blockchain/vizonator/pull/1).
- **Агентские сессии.** В настройках можно выдать или отозвать доступ и проверить разрешения и срок действия. Сайты запрашивают выдачу прав через отдельное окно подтверждения. Подпись в агентской сессии ограничивается полномочиями, полученными от ноды. [Управление доступом](https://github.com/VIZ-Blockchain/vizonator/commit/1af717f4c6a65649df909c660d23bdc09fa31c88), [подтверждение запроса сайта](https://github.com/VIZ-Blockchain/vizonator/commit/411b0cef99a25db4bca28bf4b41a72d3d5dbe00e).

## Pull requests

- **Расширение.** [#1 — подпись данных через sign_data](https://github.com/VIZ-Blockchain/vizonator/pull/1), [#2 — доступность с клавиатуры и для экранных дикторов](https://github.com/VIZ-Blockchain/vizonator/pull/2).

Шифрование, переход на Manifest V3, операции рынков и агентские сессии опубликованы прямыми коммитами, указанными в описании.
