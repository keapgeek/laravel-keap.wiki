The task entrypoints allow users to create and update tasks and their outcome.

The task model has the following attributes:

```php
[
  "id" => int
  "completed" => bool,
  "contact" => object,
  "creation_date" => datetime,
  "description" => string,
  "due_date" => datetime,
  "funnel_id" => int,
  "jgraph_id" => int,
  "modification_date" => datetime,
  "priority" => int,
  "remind_time" => int, // see below for valid values
  "title" => string
  "type" => string,
  "url" => string,
  "user_id" => int
]
```

# List

The method `list` retrieves a list of all the tasks.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::task()->list([
    'completed' => ?bool,
    'contact_id' => ?int,
    'has_due_date' => ?bool,
    'limit' => ?int,
    'offset' => ?int,
    'order' => ?string,
    'since' => ?string,
    'until' => ?string,
    'user_id' => ?int
]);
```

This method accepts different optional parameters, to query on:

-   `completed` is the boolean of the task, if completed or not.
-   `contact_id` is the contact id of the contact.
-   `has_due_date` is a boolean describing whether the task has a due date.
-   `limit` is the amount of tasks to return, it defaults to 1000.
-   `offset` is the first item that starts the set, it defaults to 0.
-   `order` is a string to order the tasks by.
-   `since` is the date to start searching from.
-   `until` is the date to end searching to.
-   `user_id` is the user who owns the task.

It returns an array with all the tasks that fullfill the criteria.

You can input any Carbon parsable string in the date fields, since they will automatically be converted into timestamps using Carbon::parse.

# Count

The method `count` returns the count of items in the query.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::task()->count([
    'completed' => ?bool,
    'contact_id' => ?int,
    'has_due_date' => ?bool,
    'limit' => ?int,
    'offset' => ?int,
    'order' => ?string,
    'since' => ?string,
    'until' => ?string,
    'user_id' => ?int
]);
```

As for the list, this method accepts optional parameters, to query on.

It returns an integer.

# Create

The method `create` creates a Task for a given contact. It must contain at least one item in `title` or `due_date` all the other attributes are optional.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::task()->create([
    'completed' => ?bool,
    'completion_date' => ?string,
    'contact_id' => ?int,
    'creation_date' => ?string,
    'title' => ?string, // Title or Due Date
    'due_date' => ?string,  // are required
    'type' => ?string,
    'description' => ?string,
    'funnel_id' => ?int,
    'jgraph_id' => ?int,
    'modification_date' => ?string,
    'priority' => ?int, //0, 1, 2 or 3
    'remind_time' => ?int, //see description for acceptable values
    'type' => ?string,
    'url' => ?string,
    'user_id' = ?int,
]);
```

You can input any Carbon parsable string in the date fields, since they will automatically be converted into timestamps using Carbon::parse.

All fields that are preceded by '?' are optional, and must not be included to make a successful request.

The priority is a integer between 0 and 3 (critical). The remind time is the value in minutes before start_date to show a reminder. The acceptable values are
5, 10, 15, 30, 60, 120, 240, 480, 1440, 2880.

If a user is specified via user_id, he will be notified.

This method will return the task model, with a task id, and created and updated timestamps.

# Find

The `find` method allows to retrieve the Task model from the id of the Task.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::task()->find($id);
```

This method returns the task model or null if not found.

# Search

The `search` method allows to query for the tasks belonging to the authenticated user.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::task()->search([
    'completed' => ?bool,
    'contact_id' => ?int,
    'has_due_date' => ?bool,
    'limit' => ?int,
    'offset' => ?int,
    'order' => ?string,
    'since' => ?string,
    'until' => ?string,
]);
```

You can input any Carbon parsable string in the date fields, since they will automatically be converted into timestamps using Carbon::parse.

# Update

The method `update` updates the task given the id, and the data to update, in the same format as in the create method.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::task()->update($task_id, [
    'completed' => ?bool,
    'completion_date' => ?string,
    'contact_id' => ?int,
    'creation_date' => ?string,
    'title' => ?string,
    'due_date' => ?string,
    'type' => ?string,
    'description' => ?string,
    'funnel_id' => ?int,
    'jgraph_id' => ?int,
    'modification_date' => ?string,
    'priority' => ?int,
    'remind_time' => ?int,
    'type' => ?string,
    'url' => ?string,
    'user_id' = ?int,
]);
```

Only the selected keys will be updated. So the one that must remain the same, can be excluded.

This method returns the updated task model. If the task is not found, it will return null.

You can input any Carbon parsable string in the date fields, since they will automatically be converted into timestamps using Carbon::parse.

# Replace

The method `replace` replaces completely the existing task. It will updated all the submitted fields and replace the other with the default values.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::task()->replace($task_id, [
    'completed' => ?bool,
    'completion_date' => ?string,
    'contact_id' => ?int,
    'creation_date' => ?string,
    'title' => ?string, //Title or Due Date
    'due_date' => ?string, // are required.
    'type' => ?string,
    'description' => ?string,
    'funnel_id' => ?int,
    'jgraph_id' => ?int,
    'modification_date' => ?string,
    'priority' => ?int,
    'remind_time' => ?int,
    'type' => ?string,
    'url' => ?string,
    'user_id' = ?int,
]);
```

The title or due date are required, all the other attributes are optional.

This method returns the updated task model. If the task is not found, it will return null.

You can input any Carbon parsable string in the date fields, since they will automatically be converted into timestamps using Carbon::parse.

# Delete

The `delete` method allows to delete a task given its id.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::task()->delete($id);
```

This method returns true, if the task has been deleted, or null if not found.

# Model

The method `model` retrieves information about the custom fields and properties on the Keap task model.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::task()->model();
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

The response includes an array of custom fields, each representing a custom property set in your Keap dashboard. If these custom fields are configured, the response will return an array containing all custom task properties. Each element in this array is itself an array that includes all options and values configured, depending on the type of field selected.
