# Changelog

All notable changes to the IZE AIspace standard are documented in this file.
Format based on [Keep a Changelog](https://keepachangelog.com/),
versioning follows [Semantic Versioning](https://semver.org/).

Starting from version 1.3, the standard version and API version share a
single number (previously used separately: Standard v1.0 / API v1.3).

---

## [1.3] - 2025-10-27

First public release of the standard. Versions 1.0-1.2 were internal
development iterations and were not separately published or documented —
they are therefore represented in this history as a single 1.3 release.

### Added
- Unified JSON-LD layer generation (Schema.org + `aispace` extension)
  for all website pages.
- REST API at `izecom.ru/aispace/api/` with HMAC-SHA256 request
  verification (`site|path|ts`), signature validity — 60 seconds.
- Synchronization of client websites with the central IZE server
  (`update-clients.php`, `sync.php`).
- Unified reference of `ai:content-type` (26 values) and `ai:intent`
  (29 values) tokens, deployed across five client sites: masterclass64.ru,
  ak-tr.ru, alfakroshka.ru, novsteni.ru, izecom.ru.
- Compatibility with ChatGPT, Gemini, Claude, YandexGPT, and other systems.

### Fixed
- Fixed AIspace endpoint compatibility with PHP 5.6+ on client sites.

### Changed
- Clarified environment requirements: PHP 5.6+ supported, PHP 8.0+
  recommended.

---

## Русская версия

Все значимые изменения стандарта IZE AIspace фиксируются в этом файле.
Формат основан на [Keep a Changelog](https://keepachangelog.com/ru/1.0.0/),
нумерация версий — [Semantic Versioning](https://semver.org/lang/ru/).

С версии 1.3 версия стандарта и версия API объединены в единый номер
(ранее использовались раздельно: Standard v1.0 / API v1.3).

---

## [1.3] - 2025-10-27

Первый публичный релиз стандарта. Версии 1.0–1.2 были внутренними
итерациями разработки и отдельно не публиковались/не документировались —
поэтому в истории версий представлены единым релизом 1.3.

### Added
- Генерация единого JSON-LD слоя (Schema.org + расширение `aispace`)
  для всех страниц сайта.
- REST API на `izecom.ru/aispace/api/` с HMAC-SHA256 верификацией
  запросов (`site|path|ts`), срок действия подписи — 60 секунд.
- Синхронизация клиентских сайтов с центральным сервером IZE
  (`update-clients.php`, `sync.php`).
- Единый справочник токенов `ai:content-type` (26 значений) и
  `ai:intent` (29 значений), развёрнут на пяти сайтах клиентов:
  masterclass64.ru, ak-tr.ru, alfakroshka.ru, novsteni.ru, izecom.ru.
- Совместимость с ChatGPT, Gemini, Claude, YandexGPT и другими системами.

### Fixed
- Исправлена совместимость AIspace-эндпоинта с PHP 5.6+ на стороне
  клиентских сайтов.

### Changed
- Уточнены требования к окружению: PHP 5.6+ поддерживается, PHP 8.0+
  рекомендуется.
