Through the Tag endpoint we can retrieve the list of all tag, create or delete tags, tag contacts or create a tag category.

The tag model has the following attributes:
```php
[
  "id" => int,
  "name" => string,
  "description" => string,
  "category" => [
    "id" => int,
    "name" => string,
    "description" => string,
  ]
]
```
# List

The method `list` retrieves a list of all the tags.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::tag()->list([
    'category' => ?int,
    'limit' => ?int,
    'offset' => ?int,
    'name' => ?string,
]);
```

This method accepts different optional parameters to query on:

-   `category` is the id of the tag category
-   `limit` is the amount of tags to return
-   `offset` is the first item that starts the set
-   `name` is the string to filter for in the name of the tags.

It returns an array with all the retrieved Tag Models.

# Count

The method `count` returns the count of items in the query.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::tag()->count([
    'category' => ?int,
    'name' => ?string,
]);
```

As for the list, this method accepts different optional parameters, to query on:

-   `category` is the id of the tag category.
-   `name` is the string to filter for in the name of the tags.

# Create

The `create` method creates a new Tag.

Via the `create` method, we can create a new Tag specifying the name and eventually the description of the tag. If the Category id is not specified, the Tag will be assigned to the Uncategorized tag.

The create method takes the following parameters:

```php
use KeapGeek\Keap\Facades\Keap;

Keap::tag()->create([
    'name' => string,
    'description' => ?string,
    'category_id' => ?int,
]);
```

If the `name` already exists for the given `$categoryId` Keap will return a BadRequest exception.

The description can be omitted, and will result in a empty string. It can be eventually modified through the Keap App.

The method returns the newly created Tag model.


# Find

The `find` method retrieves the tag model, given the `tag_id`.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::tag()->find($tag_id);
```

The find method simply returns the tag model given the id.

# Apply To Contacts

The `applyToContacts` method applies a tag, given the tag_id, to an array of contact ids

```php
use KeapGeek\Keap\Facades\Keap;

Keap::tag()->applyToContacts(
    int $tag_id,
    array $contact_ids
);
```

This method will return an array of the same size with contact id as key, and as value one of these possible strings: "SUCCESS", "DUPLICATE", "CONTACT_NOT_FOUND", "TAG_ID_NOT_FOUND", "FAILURE", "NO_PERMISSION".

As an example:

```php
[
    13 => "SUCCESS",
    18 => "CONTACT_NOT_FOUND",
    101 => "DUPLICATE"
]
```

# Remove Tag from Contact

The `removeFromContact` method removes a tag, given the tag_id, to a single contact_id

```php
use KeapGeek\Keap\Facades\Keap;

Keap::tag()->removeFromContact(
    int $tag_id,
    int $contact_id
);
```

It will return a boolean value indicating weather the request has succeded.

# Remove Tag from Contacts

The `removeFromContacts` method removes a tag, given the tag_id, to an array of contact ids

```php
use KeapGeek\Keap\Facades\Keap;

Keap::tag()->removeFromContacts(
    int $tag_id,
    array $contact_ids
);
```

It will return a boolean value indicating weather the request has succeded.

# Create Category

The `createCategory` method creates a new category

The create method takes the following parameters:

```php
use KeapGeek\Keap\Facades\Keap;

Keap::tag()->createCategory([
    'name' => string,
    'description' => ?string,
]);
```

If the `$name` already exists, Keap will return a BadRequest exception with Duplicate Name message.

The description can be omitted, and will result in a empty string. It can be eventually modified through the Keap App.

The method returns an array with the id of the new category and the given name and description.

```php
[
  "id" => int,
  "name" => $name,
  "description" => $description
]
```

# List Contacts

The method `listContacts` returns an array with a list of contacts that have a given tag applied.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::tag('v2')->listContacts(
    int $tag_id, [
        'limit' => ?int,
        'offset' => ?int,
    ]
);
```

The required argument is the tag_id, to query for. The optional parameters are the limit and the offset of the query:

-   `limit` is the amount of contacts to return, it defaults to 1000.
-   `offset` is the first item that starts the set, it defaults to 0.

# List Companies

The method `listCompanies` returns an array with a list of companies that have a given tag applied.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::tag('v2')->listCompanies(
    int $tag_id, [
        'limit' => ?int,
        'offset' => ?int,
    ]
);
```

The required argument is the tag_id, to query for. The optional parameters are the limit and the offset of the query:

-   `limit` is the amount of companies to return, it defaults to 1000.
-   `offset` is the first item that starts the set, it defaults to 0.
