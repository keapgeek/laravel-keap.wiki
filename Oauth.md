

The User Info retrieves information for the current authenticated user, via the Oauth. There is only one available method `user`.

# User

The method `model` retrieves information about who has logged in, in the current Laravel App.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::oauth()->user();
```

This method will return the following:

```php
[
    'email': string,
    'family_name': string,
    'given_name': string,
    'global_user_id': int,
    'infusionsoft_id': string,
    'is_admin': bool,
    'middle_name': string,
    'preferred_name': string,
    'sub': string
]
```

The response contains various strings that indentify the user. The `sub` field to my current knowledge, is a string that represents the id of the user in the local app database.
