The Locale entrypoint allows to retrieve countries list and dropdown options for your custom forms.

# Countries

The method `countries` retrieves all the available countries.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::locale()->countries();
```

It returns an array with the country iso code as key and the country name as value.

# Provinces

The method `provinces` retrieves a list of all the provinces of a country.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::locale()->provinces(string $country_code);
```

The input argument is a string of the iso country code, the return is an array with the province code as key and the province name as value.

# Dropdown

The method `dropdown` retrieves a list of the default dropdown options.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::locale()->dropdown(string $type);
```

The input argument is a string which can be:
_"contact", "fax", "phone", "suffix", "title"_.

This method returns an array with the default dropdown options for that type.
