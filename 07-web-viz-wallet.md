# Web VIZ Wallet

В Web VIZ Wallet добавлено шифрование ключей на устройстве пользователя и поддержка новых операций VIZ. [Веб-кошелёк](https://wallet.viz.world/).

- **Хранение ключей.** Зашифрованный контейнер использует AES-GCM и ключ, полученный из парольной фразы через PBKDF2. Поддержаны блокировка, импорт и экспорт контейнера, а на совместимых устройствах — разблокировка через passkey с WebAuthn PRF. [Шифрование](https://github.com/VIZ-Blockchain/WebVIZWallet/commit/04bd45decf735b7723f938ea459eae2f1ffb2e62), [блокировка](https://github.com/VIZ-Blockchain/WebVIZWallet/commit/33cc628ff89cbda9a203eba64d4f766ed015a5d6), [импорт и экспорт](https://github.com/VIZ-Blockchain/WebVIZWallet/commit/d0d9511733da0815f00d458b6df6d9a27367ba1a), [passkey](https://github.com/VIZ-Blockchain/WebVIZWallet/commit/ca8680ffc4d92b1332a4b488e6df0cde9bca1e46).
- **Операции.** Добавлены управление ликвидностью рынков прогнозов и конструктор предложений с несколькими подписями. Формы голосования в DAO показывают порог долей. [Ликвидность](https://github.com/VIZ-Blockchain/WebVIZWallet/commit/536dadb0ec99871add1ab30c56ca6a5946f4bbd3), [предложения](https://github.com/VIZ-Blockchain/WebVIZWallet/commit/f3096582af36a7afa3c0647e535772f6e58ff931), [порог голосования](https://github.com/VIZ-Blockchain/WebVIZWallet/commit/f4d3b592f8ae6eed37b4e8cd1629ac8ab67f0d20).
- **Агентские сессии.** Кошелёк выдаёт и отзывает агентские права, показывает разрешения и срок действия, поддерживает вход агентским ключом. На странице настройки операции сгруппированы, сгенерированный ключ можно скопировать нажатием. [Управление агентами](https://github.com/VIZ-Blockchain/WebVIZWallet/commit/fc2379fdb8a95a8e6b4240e39678e8a36114f10b), [вход](https://github.com/VIZ-Blockchain/WebVIZWallet/commit/41bbce3fe89364b73ce75e9659a993148c9f1a59), [форма настройки](https://github.com/VIZ-Blockchain/WebVIZWallet/commit/f33751f65460c5e700d04287953db845c8432de9).
- **Прямые ссылки.** Ссылки открывают конкретную форму и позволяют выбрать сохранённый аккаунт. [Схема ссылок](https://github.com/VIZ-Blockchain/WebVIZWallet/blob/master/DEEPLINKS.md).

## Pull requests

- **Кошелёк.** [#1 — переключение языка при переходе по прямой ссылке](https://github.com/VIZ-Blockchain/WebVIZWallet/pull/1), [#2 — доступность для экранных дикторов](https://github.com/VIZ-Blockchain/WebVIZWallet/pull/2).

Шифрование, блокировка, импорт и экспорт контейнера, passkey, новые операции и агентские сессии опубликованы прямыми коммитами, указанными в описании.
