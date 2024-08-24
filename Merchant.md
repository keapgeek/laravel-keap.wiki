The Merchant end point allows to retrieve the merchant accouts.

## Default

The method `default` retrieves the default merchant account.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::merchant()->default();
```

## List

The method `list` retrieves a list of all the merchant accounts.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::merchant()->list();
```
