Through the Email Address endpoint you can replace the opt-in reason and the marketable state of a specific email address.

# Update Status

The method `replace` retrieves information about the custom fields and properties on the Keap order model.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::emailAddress()->updateStatus(
    string $email,
    bool $opted_in,
    ?string $opt_in_reason
);
```

This method accepts the `email` as a string, the `opted_in` state as a boolean and a optional `opt_in_reason` as a string.

If no reason is provided, the default value set in the [Config file](/docs/config) will be used.
