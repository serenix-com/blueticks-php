# Blueticks PHP SDK

Official PHP SDK for the [Blueticks](https://blueticks.co) API.

## Install

```bash
composer require blueticks/blueticks
```

You also need a PSR-18 HTTP client. Any of these will do:

```bash
composer require guzzlehttp/guzzle      # most common
# or
composer require symfony/http-client
# or
composer require php-http/curl-client php-http/message
```

## Quickstart

```php
<?php

require 'vendor/autoload.php';

use Blueticks\Blueticks;

$client = new Blueticks(['apiKey' => getenv('BLUETICKS_API_KEY')]);

$account = $client->account->retrieve();

echo $account->name;
```

## Pricing

The API runs on a cloud WhatsApp number that stays connected 24/7, linked to your own WhatsApp. Plans start at $15 a month for 1 number ($39 for 3 numbers, $99 for 10; yearly is 20% off). The 7-day free trial is for new accounts only, needs no card, and covers 1 number and up to 3 chats. Details: https://dev.blueticks.co/pricing

## Supported PHP versions

- PHP 8.1, 8.2, 8.3

## License

MIT
