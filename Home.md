# Onlinesim PHP API

Wrapper for automatic reception of SMS-messages by onlinesim.ru

## Where apikey?

You need to create an account [HERE](https://onlinesim.ru/auth/register) and go to profile to get [APIKEY](https://onlinesim.ru/v2/pages/profile)

## Installation

Require this package in your `composer.json` or install it by running:
```
composer require s00d/onlinesim-api
```

## Basic Usage

```php
use s00d\OnlineSimApi\OnlineSimApi;
...
$request = new OnlineSimApi('apikey', 'locale', 'dev_id');
$api - $request->{apiname}()->...
```

## IO

```php
use s00d\OnlineSimApi\OnlineSimApi;
...
$request = new OnlineSimApi('apikey', 'locale', 'dev_id');
$request->setIo();
$api - $request->{apiname}()->...
```


### Params

Name | Description
| ----------------- | ------------ |
apikey | your apikey from onlinesim.ru
locale | locale ru or en
dev_id | your dev_id, not require

## API

[GetUser API](https://github.com/s00d/onlinesim-php-api/wiki/GetUser) 

[GetNumbers API](https://github.com/s00d/onlinesim-php-api/wiki/GetNumbers) 

[GetRent API](https://github.com/s00d/onlinesim-php-api/wiki/GetRent) 

[GetProxy API](https://github.com/s00d/onlinesim-php-api/wiki/GetProxy) 

[GetFree API](https://github.com/s00d/onlinesim-php-api/wiki/GetFree) 