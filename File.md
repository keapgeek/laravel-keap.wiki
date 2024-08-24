These entry points allow you to upload, retrieve, list or delete the files you have in the database, which can be digital products, images, or attachments for your emails.

The file model has the following attributes:

```php
[
  "id" => int
  "category" => string //Enum, see below
  "contact_id" => int,
  "created_by" => int,
  "date_created" => datetime,
  "download_url" => string,
  "file_box_type" => string, //Enum, see below
  "file_name" => string,
  "file_size" => int,
  "last_updated" => datetime,
  "public" => boolean,
  "remote_file_key" => string,
]
```

The `category` field can only be:
_"Attachments", "Cart", "Documents", "Hidden", "Invoice", "Logo", "Tickets", "Webform", "Funnel"_.

The `file_type_box` field can only be:
_"Application", "Image", "Fax", "Attachment", "Ticket", "Contact", "DigitalProduct", "Import", "Hidden", "WebForm", "StyledCart", "ReSampledImage", "TemplateThumbnail", "Funnel", "LogoThumbnail", "Unlayer"_.

# List

The method `list` retrieves a list of all files.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::file()->list([
    'contact_id' => ?int,
    'limit' => ?integer,
    'offset' => ?integer,
    'name' => ?string,
    'permission' => ?string,
    'type' => ?string,
    'viewable' => ?string,
]);
```

This method accepts different optional parameters to query on:

-   `contact_id` is the contact, whose file you are querying for.
-   `limit` is the amount of contacts to return, it defaults to 1000.
-   `offset` is the first item that starts the set, it defaults to 0.
-   `name` is to filter files based on the string, if preceded or followed by `*`, it will act as a LIKE query.
-   `permission` is who has permission to access the file. It can be _"USER", "COMPANY",_ or _"BOTH"_.
-   `type` is the type of file to query for, which can be _"Application", "Image", "Fax", "Attachment", "Ticket", "Contact", "DigitalProduct", "Import", "Hidden", "WebForm", "StyledCart", "ReSampledImage", "TemplateThumbnail", "Funnel", "LogoThumbnail", "Unlayer"_.
-   `viewable` includes public or private files in the response. It can be _"PUBLIC", "PRIVATE"_ or _"BOTH"_.

It returns the file model.

# Count

The method `count` returns the count of items in the query.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::file()->count([
    'contact_id' => ?int,
    'limit' => ?integer,
    'offset' => ?integer,
    'name' => ?string,
    'permission' => ?string,
    'type' => ?string,
    'viewable' => ?string,
]);
```

As for the list method, it accepts the same optional parameters to query on.

# Upload

The `upload` method uploads a new file for the authenticated user.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::file()->upload(
    string $file_name,
    string $file_data,
    bool $is_public = false,
    ?int $contact_id = null,
);
```

The `file_name` is the string name of the uploaded file.

The `file_data` is the file content.

The bool `is_public` indicates whether the uploaded file is public or not.

If a `contact_id` is provided, the file association will be automatically set for the contact id.

# Find

The `find` method retrieves the file model, given the `file_id`.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::company()->find($file_id, [
    'file_data',
    'custom_fields',
]);
```

The find method has two arguments, the first is the id of the file, and the second, which is optional, is an array of additional fields that can be retrieved, not included in the default response.

# Delete

The method `delete` deletes the specified file.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::file()->delete(int $file_id);
```

This method will return true.

# Replace

The `replace` method substitues a given file with another.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::file()->replace(
    int $file_id,
    string $file_name,
    string $file_data,
    bool $is_public = false,
    ?int $contact_id = null,
);
```

The `file_name` is the string name of the uploaded file.

The `file_data` is the file content.

The bool `is_public` indicates whether the uploaded file is public or not.

If a `contact_id` is provided, the file association will be automatically set for the contact id.

The replace method returns the replaced file model.
