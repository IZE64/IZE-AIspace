# IZE AIspace™

**AI-Friendly Website Standard developed by IZE Web Design Studio**  
[https://izecom.ru/aispace/](https://izecom.ru/aispace/)

---

## Overview

**IZE AIspace™** is a data structuring standard that makes websites fully interpretable by artificial intelligence — large language models (LLMs), search engines, and voice assistants.

Websites powered by IZE AIspace automatically generate structured JSON-LD data that can be read and understood by AI systems such as ChatGPT, Gemini, Claude, YandexGPT, and others.

AIspace ensures consistent, verifiable, and machine-readable representation of a website's structure, even if traditional SEO tags or Schema.org markup are missing.

---

## Directory Structure

### On the IZE server (`izecom.ru`)

```
/aispace/
├── ai-endpoint.php        # Main API endpoint (v1.3)
├── api.php                # REST API logic and HMAC verification
├── latest.php             # Link to the latest endpoint version
├── update-clients.php     # Synchronization with client sites
├── /classes/
│   ├── Aispace.php        # AIspace core class
│   └── AispaceClient.php  # Client database and admin methods
├── admin.php              # Administrative panel
├── config.php             # Configuration and constants
└── .htaccess              # Routing for /aispace/api/
```

### On client websites

```
/ai-endpoint/
├── ai-endpoint.php        # Client endpoint generating JSON-LD
└── sync.php               # Synchronization with izecom.ru

/templates/include/header.php  # Head integration with AIspace
/config.php                    # API key and constants
/.htaccess                     # Routing for /ai-endpoint/
```

---

## Key Features

- Generates unified JSON-LD structure for all website pages  
- Compatible with Schema.org and AI systems (ChatGPT, Gemini, Claude, YandexGPT, etc.)  
- Secure HMAC-SHA256 authentication  
- Client synchronization with central IZE AIspace server  
- Compatible with PHP 5.6+ (PHP 8.0+ recommended)  
- Integrated into all websites developed by IZE  

---

## Operation Principle

1. The client website sends a signed request to the IZE AIspace API:

```
https://izecom.ru/aispace/api/?site=https://example.com&path=/catalog/&ts=1730043124&sig=...
```

2. The API:
   - Verifies HMAC signature and timestamp  
   - Gathers and structures the website data  
   - Returns JSON-LD (Schema.org + AIspace extension)

3. The client includes the result inside `<head>`:

```php
<script type="application/ld+json">
<?= $json ?>
</script>
```

### Example API Response

```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "NOVSTENI",
  "url": "https://www.novsteni.ru",
  "logo": "https://www.novsteni.ru/images/logo.png",
  "sameAs": ["https://vk.com/novsteni"],
  "aispace": {
    "version": "1.3",
    "generated": "2025-10-27T09:00:00+03:00",
    "source": "IZE AIspace API",
    "verifiedBy": "IZE Web Design Studio (https://izecom.ru)"
  }
}
```

### Security

- API key is stored only on the client server  
- The key is never exposed in the browser or page source  
- Signatures use HMAC-SHA256 (`site|path|ts`)  
- Signature validity period: 60 seconds  

### Version

**IZE AIspace v1.3**  
Release date: October 27, 2025  
Author: Anatoly Yefremov  
Developer: IZE Web Design Studio  
Website: [https://izecom.ru](https://izecom.ru)  
Version history: [CHANGELOG.md](./CHANGELOG.md)

### License

This project is proprietary.  
Use of IZE AIspace is allowed only within websites developed or authorized by IZE Web Design Studio.  
For licensing and integration inquiries, contact: [office@izecom.ru](mailto:office@izecom.ru)

---

## Русская версия

**Стандарт «AI-дружественных сайтов™», разработанный Студией веб-дизайна IZE**  
[https://izecom.ru/aispace/](https://izecom.ru/aispace/)

---

## Общее описание

**IZE AIspace™** — это стандарт структурирования данных сайта, который делает его понятным для искусственного интеллекта: нейросетей, поисковых систем и голосовых ассистентов.

Благодаря технологии IZE AIspace сайты формируют единый слой данных JSON-LD, читаемый нейросетями (ChatGPT, Gemini, Claude, YandexGPT и др.), что позволяет системам искусственного интеллекта корректно интерпретировать структуру и смысл сайта даже при отсутствии SEO-тегов или Schema.org-разметки.

---

## Структура каталогов

### На сервере IZE (`izecom.ru`)

```
/aispace/
├── ai-endpoint.php        # основной endpoint API (v1.3)
├── api.php                # REST API и проверка HMAC-подписи
├── latest.php             # ссылка на актуальную версию endpoint
├── update-clients.php     # синхронизация сайтов клиентов
├── /classes/
│   ├── Aispace.php        # основной класс логики
│   └── AispaceClient.php  # методы работы с базой клиентов
├── admin.php              # административный интерфейс
├── config.php             # конфигурация и ключи
└── .htaccess              # маршрутизация API-запросов
```

### На сайтах клиентов

```
/ai-endpoint/
├── ai-endpoint.php        # клиентский endpoint для JSON-LD
└── sync.php               # синхронизация с izecom.ru

/templates/include/header.php  # подключение блока JSON-LD
/config.php                    # SITE_NAME и API-ключ
/.htaccess                     # маршрутизация /ai-endpoint/
```

---

## Принцип работы

1. Сайт-клиент отправляет запрос:

```
https://izecom.ru/aispace/api/?site=https://example.com&path=/catalog/&ts=1730043124&sig=...
```

2. API:
   - проверяет подпись HMAC и срок действия  
   - собирает и структурирует данные сайта  
   - возвращает JSON-LD (Schema.org + AIspace)

3. На сайте-клиенте результат включается в `<head>` страницы:

```php
<script type="application/ld+json">
<?= $json ?>
</script>
```

### Пример ответа API

```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "NOVSTENI",
  "url": "https://www.novsteni.ru",
  "logo": "https://www.novsteni.ru/images/logo.png",
  "sameAs": ["https://vk.com/novsteni"],
  "aispace": {
    "version": "1.3",
    "generated": "2025-10-27T09:00:00+03:00",
    "source": "IZE AIspace API",
    "verifiedBy": "Студия IZE (https://izecom.ru)"
  }
}
```

### Безопасность

- API-ключ хранится только на сервере клиента  
- Ключ никогда не передаётся в браузер  
- Подпись формируется по схеме HMAC-SHA256 (`site|path|ts`)  
- Срок действия подписи — 60 секунд  

### Версия

**IZE AIspace v1.3**  
Дата выпуска: 27 октября 2025 г.  
Автор: Ефремов Анатолий  
Разработчик: Студия веб-дизайна IZE  
Сайт: [https://izecom.ru](https://izecom.ru)  
История версий: [CHANGELOG.md](./CHANGELOG.md)

### Лицензия

Проект является собственностью Студии IZE.  
Использование IZE AIspace разрешено только на сайтах, разработанных или авторизованных Студией IZE.  
По вопросам лицензирования и интеграции обращайтесь: [office@izecom.ru](mailto:office@izecom.ru)
