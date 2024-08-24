
Notes are small pieces of text that can be assigned to a contact, for remembering information about his status.

The lighter Keap versions only support a reduced note, in which is only a text field(`body`). 

Keap ultimate supports the more advanced Note system, which can be differentiate by type, have a title and a body, and can be assigned to a user.

The Note model has the following attributes:

```php
[
  "id" => int
  "title" => string
  "body" => string
  "type" => "Appointment" //or any other available type
  "contact_id" => int
  "user_id" => int
  "last_updated_by" => ?int
  "date_created" => datetime
  "last_updated" => datetime
]
```

# List

The method `list` retrieves a list of all the notes.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::note()->list([
    'contact_id' => ?int,
    'limit' => ?int,
    'offset' => ?int,
    'user_id' => ?int,
]);
```

This method accepts different optional parameters, to query on:

-   `contact_id` is the contact id of the contact
-   `limit` is the amount of notes to return, it defaults to 1000.
-   `offset` is the first item that starts the set, it defaults to 0.
-   `user_id` is the user to query for.

It returns an array with all the retrieved Notes Models.

# Count

The method `count` returns the count of items in the query.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::affiliate()->count([
    'contact_id' => ?int,
    'user_id' => ?int,
]);
```

As for the list, this method accepts optional parameters, to query on:

-   `contact_id` is the contact id of the contact
-   `user_id` is the user to query for..

# Create

The method `create` creates a Note for a specific contact.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::note()->create([
    'contact_id' => int,  //required
    'title' => ?string, // Title or Body
    'body' => ?string,  // are required
    'type' => ?string,
    'user_id' = ?int,
]);
```

Title or Body are required. They appear both only in the Keap Ultimate version. For the lighter versions the Body overwrites the Title.

The type can be one of these: 'Appointment', 'Call', 'Email', 'Fax', 'Letter', or 'Other'. If none is assigned it will default to null.

All fields that are preceded by '?' are optional, and must not be included to make a successful request.

If a user is specified via user_id, he will be notified.

This method will return the note model, with a note id, and created and updated timestamps.

# Find

The `find` method allows to retrieve the note model from the id of the note.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::note()->find($id);
```

This method returns the note model or null if not found.

# Update

The method `update` updates the note given the id, and the data to update, in the same format as in the create method.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::note()->update($note_id, [
    'contact_id' => ?int,
    'title' => ?string,
    'body' => ?string,
    'type' => ?string,
    'user_id' = ?int,
]);
```

Only the selected keys will be updated. So the one that must remain the same, can be excluded.

This method returns the updated note model. If the note is not found, it will return null.

# Replace

The method `replace` replaces completely the existing note. It will updated all the submitted fields and replace the other with the default values.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::note()->replace($note_id, [
    'contact_id' => ?int,
    'title' => ?string,
    'body' => ?string,
    'type' => ?string,
    'user_id' = ?int,
]);
```

For the replace method, the contact_id must be specified. If is not the same, it will be replaced with the submitted value.

This method returns the updated note model. If the note is not found, it will return null.

# Delete

The `delete` method allows to delete a note from the id of the note.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::note()->delete($id);
```

This method returns true, if the note has been deleted, or null if not found.

# Model

The method `model` retrieves information about the custom fields and properties on the Keap note model.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::note()->model();
```

This method will return two arrays:

```php
[
    "custom_fields" => [
        ...
    ],
    "optional_properties" => [string],
]
```

The response includes an array of custom fields, each representing a custom property set in your Keap dashboard. If these custom fields are configured, the response will return an array containing all custom note properties. Each element in this array is itself an array that includes all options and values configured, depending on the type of field selected.
