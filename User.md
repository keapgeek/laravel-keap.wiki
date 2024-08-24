Through the User endpoint we can retrieve the list of all users, invite a new one or obtain the Email Signature Snippet.

A User, for Keap, is a model with the following attributes:

```php
[
  "address" => [string]
  "website" => null|string
  "partner" => bool
  "status" => "Invited" / "Active" /  "Inactive"
  "company_name" => null|string
  "email_address" => string
  "phone_numbers" => []
  "fax_numbers" => []
  "given_name" => string
  "family_name" => null|string
  "middle_name" => null|string
  "preferred_name" => null|string
  "time_zone" => null|string
  "job_title" => null|string
  "infusionsoft_id" => string
  "date_created" => datetime
  "created_by" => int
  "last_updated" => datetime
  "last_updated_by" => int
  "global_user_id" => null|int
  "id" => int
]
```

Each time a user is returned will have the following attributes, with the following types.

## List

The method `list` retrieves a collection of all the users

```php
use KeapGeek\Keap\Facades\Keap;

Keap::user()->list();
```

## Create

Via the `create` method, we can invite a new user to join the application, as Admin or not. Users will be invited after calling this method, and will result as "Invited" until the person accepts the invite or refuses it.

The create method takes the following parameters:

```php
use KeapGeek\Keap\Facades\Keap;

Keap::user()->create(
    string $email,
    string $given_name,
    bool $admin = false,
    bool $partner = false
);
```

The fields that have a default value can be omitted (admin and partner).

If `admin` is not specified, or set to `false`, the new user will be created with role: Custom Non-Admin. That can be eventually modified in the User Settings in the Keap App.

If partner is set to true, and the email is not registered as a partner, the request will fail.

The method returns a whole User array of the newly created user. Most of the fields are null since they can only be updated by the invited user.

```php
[
  "address" => null,
  "website" => null,
  "partner" => true or false,
  "status" => "Invited",
  "company_name" => "",
  "email_address" => $email,
  "phone_numbers" => [],
  "fax_numbers" => [],
  "given_name" => $given_name,
  "family_name" => "",
  "middle_name" => null,
  "preferred_name" => $given_name,
  "time_zone" => null,
  "job_title" => null,
  "infusionsoft_id" => "abc123-########",
  "date_created" => datetime,
  "created_by" => int,
  "last_updated" => datetime,
  "last_updated_by" => int,
  "global_user_id" => null,
  "id" => int
]
```

The fields whose values are not specified will be filled with the corresponding information. The `$variables` come from the request sent via the Facade.

## Email Signature

The email signature method can be used to return the HTML that is appended at the end of the email, in the Signature slot of the email builder.

By knowing the user id, we can obtain the html string as:

```php
use KeapGeek\Keap\Facades\Keap;

Keap::user()->emailSignature(int $userId);
```

If the `$userId` is invalid or missing, the request will fail.

The response is a HTML string:

```html
<b>Name Surname</b><br />email@address.com
```
