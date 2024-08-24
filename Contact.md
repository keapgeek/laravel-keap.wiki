Contacts are the back bone of the Keap CRM. They have the most complex model structure. The contact model structure, which will be returned by most of the methods, is:

```php
[
'ScoreValue' => string,
'addresses' = array,
'anniversary' => datetime,
'birthday' => datetime,
'company' => object,
'company_name' => string,
'contact_type' => string
'custom_fields'	=> array,
'date_created'	=> datetime,
'email_addresses' => array,
'email_opted_in' => bool,
'email_status' => string, //ENUM
'family_name' => string,
'fax_numbers' => array,
'given_name' => string,
'id' => int,
'job_title' => string,
'last_updated' => datetime,
'lead_source_id' => int,
'middle_name' => string,
'opt_in_reason' => string,
'origin' => [
    'date' => datetime,
    'ip_address' => string,
],
'owner_id' => int,
'phone_numbers' => array,
'preferred_locale' => string,
'preferred_name' => string,
'prefix' => string,
'relationships' => array,
'social_accounts' => array,
'source_type' => string,
'spouse_name' => string,
'suffix' => string,
'tag_ids' => array,
'time_zone' => string,
'website' => string,
]
```

Depending on the Keap version, some values may be missing.
Addresses and Company key contain the object model, therefore visit the relative page on the left, to control what kind of object they are.

The email status can be on the following: _"UnengagedMarketable", "SingleOptIn", "DoubleOptin", "Confirmed", "UnengagedNonMarketable", "NonMarketable", "Lockdown", "Bounce", "HardBounce", "Manual", "Admin", "System", "ListUnsubscribe", "Feedback", "Spam", "Invalid", "Deactivated"_.

The source type can be on the following: _"APPOINTMENT", "FORMAPIHOSTED", "FORMAPIINTERNAL", "WEBFORM", "INTERNALFORM", "LANDINGPAGE", "IMPORT", "MANUAL", "API", "OTHER", "UNKNOWN"_.

# List

The method `list` retrieves the list of contacts. It returns an array of contacts.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::contact()->list([
    'email' => ?string,
    'last_name' => ?string,
    'given_name' => ?string
    'limit' => ?int,
    'offset' => ?int,
    'optional_properties' => ?array,
    'order' => ?string,
    'order_direction' => ?string, // ASCENDING or DESCENDING
    'since' => ?string,
    'until' => ?string,
]);
```

This method accepts different optional parameters, to query on:

-   `email` is email to query for.
-   `family_name` is the last name or surname.
-   `given_name` is the last name or surname.
-   `limit` is the amount of contacts to return, it defaults to 1000.
-   `offset` is the first item that starts the set, it defaults to 0.
-   `optional_properties` is a array of Contact properties that are not included by default ("lead_source_id", "custom_fields", "job_title", etc...).
-   `order` is the attribute to order the contacts by. It can be "id", "date_created", "last_updated", "name", "firstName", or "email".
-   `order_direction` can be `ASCENDING` or `DESCENDING`.
-   `since` is the date to start searching from.
-   `until` is the date to end searching from.

You can input any Carbon parsable string in the date fields, since they will automatically be converted into timestamps using Carbon::parse.

# Count

The method `count` counts a list of contacts, given the query parameters. It returns an integer.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::contact()->count([
    'email' => ?string,
    'last_name' => ?string,
    'given_name' => ?string
    'since' => ?string,
    'until' => ?string,
]);
```

This method accepts different optional parameters, to query on:

-   `email` is email to query for.
-   `family_name` is the last name or surname.
-   `given_name` is the last name or surname.
-   `since` is the date to start searching from.
-   `until` is the date to end searching from.

# Find

This method retrieves the contact information for a given contact id.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::contact()->find($contact_id, [
    'job_title', 'custom_fields', ...
]);
```

This method requires the integer `contact_id`, and as optional argument the `optional_properties`, an array of string of all the properties that should be included in the response.

# Create

Creates a new contact as the authenticated user.
Each contact will be opten in to be marketable. The default reason for opt-in can be set in the [config file](/docs/config).

```php
use KeapGeek\Keap\Facades\Keap;

Keap::contact()->create([
    'address' => ?object,
    'anniversary' => ?datetime,
    'birthday' => ?datetime,
    'company_id' => ?int,
    'contact_type' => ?string,
    'custom_fields' => ?object,
    'email' => ?string,
    'email_address' => ?object,
    'family_name' => ?string,
    'fax_numbers' => ?object,
    'given_name' => ?string,
    'job_title' => ?string,
    'lead_source_id' => ?int,
    'middle_name' => ?string,
    'opt_in_reason' => ?string,
    'origin' => ?object,
    'owner_id' => ?int,
    'phone_numbers' => ?object,
    'preferred_locale' => ?string,
    'preferred_name' => ?string,
    'prefix' => ?string,
    'social_accounts' => ?object,
    'source_type' => ?string, //ENUM
    'spouse_name' => ?string,
    'suffix' => ?string,
    'time_zone' => ?string,
    'website' => ?string,
]);
```

_Attention!_ `email_addresses` is an array of email addresses objects. If you simply have a email address, use `email` that will automatically create a new email address object.

Contact must contain at least one item in `email_addresses` or `phone_numbers`.

The element `country_code` is required if `region` is specified.

All the other fields are optional. The datetime fields will be automatically parsed by carbon.

To understand how to use the objects, please refer to the [Official Documentation](https://developer.infusionsoft.com/docs/rest/#tag/Contact/operation/createContactUsingPOST).

Not all the `time_zone` are working, you can [see a list here](https://developer.infusionsoft.com/faqs/what-timezones-do-contact-calls-accept/).

If creating a new contact after registration, we strongly recommend to use the following commands to avoid duplicates:

# Create Or Update (recommended)

Creates a new contact or updates a contact as the authenticated user.

This command is recommended to use instead of simply create, to avoid duplicates in your contact list.

Each contact will be opten in to be marketable. The default reason for opt-in can be set in the [config file](/docs/config).

```php
use KeapGeek\Keap\Facades\Keap;

Keap::contact()->createOrUpdate([
    'address' => ?object,
    'anniversary' => ?datetime,
    'birthday' => ?datetime,
    'company_id' => ?int,
    'contact_type' => ?string,
    'custom_fields' => ?object,
    'email' => ?string,
    'email_address' => ?object,
    'family_name' => ?string,
    'fax_numbers' => ?object,
    'given_name' => ?string,
    'job_title' => ?string,
    'lead_source_id' => ?int,
    'middle_name' => ?string,
    'opt_in_reason' => ?string,
    'origin' => ?object,
    'owner_id' => ?int,
    'phone_numbers' => ?object,
    'preferred_locale' => ?string,
    'preferred_name' => ?string,
    'prefix' => ?string,
    'social_accounts' => ?object,
    'source_type' => ?string, //ENUM
    'spouse_name' => ?string,
    'suffix' => ?string,
    'time_zone' => ?string,
    'website' => ?string,
], string $duplicate_option);
```

_Attention!_ `email_addresses` is an array of email addresses objects. If you simply have a email address, use `email` that will automatically create a new email address object.

Contact must contain at least one item in `email_addresses` or `phone_numbers`.

The element `country_code` is required if `region` is specified.

All the other fields are optional. The datetime fields will be automatically parsed by carbon.

The `duplicate_option` is set by default to _Email_, if not specified, another option is _EmailAndName_.

To understand how to use the objects, please refer to the [Official Documentation](https://developer.infusionsoft.com/docs/rest/#tag/Contact/operation/createOrUpdateContactUsingPUT).

Not all the `time_zone` are working, you can [see a list here](https://developer.infusionsoft.com/faqs/what-timezones-do-contact-calls-accept/).

# Update

This method updates a contact with only the values provided.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::contact()->update(int $contact_id, [
    'key' => 'value',
]);
```

See the previous method for more information about the available parameters.

# Delete

The `delete` method allows to delete a contact given its id.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::contact()->delete($contact_id);
```

This method returns true, if the contact has been deleted, or null if not found.

# Model

The method `model` retrieves information about the custom fields and properties on the Keap contact model.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::contact()->model();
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

The response includes an array of custom fields, each representing a custom property set in your Keap dashboard. If these custom fields are configured, the response will return an array containing all custom contact properties. Each element in this array is itself an array that includes all options and values configured, depending on the type of field selected.

# List Tags

Via the `tags` method, you can obtain a list of all the tags applied to the contact.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::contact()->tags(int $contact_id, [
        'limit' => int,
        'offset' => int,
    ]);
```

This method accepts 2 optional parameters, to query on:

-   `limit` is the amount of tags to return, it defaults to 1000.
-   `offset` is the first item that starts the set, it defaults to 0.

It will return an array with all the tags models, see more [in the Tag page](/docs/api/v1/tag).

# Apply Tags

Via the `tag` method, you can tag a contact with an array of tag ids.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::contact()->tag(int $contact_id, array $tag_ids);
```

It will return an array with all the tags ids as key , see more [in the Tag page](/docs/api/v1/tag).

This method will return an array of the same size with contact id as key, and as value one of these possible strings: _"SUCCESS", "DUPLICATE", "CONTACT_NOT_FOUND", "TAG_ID_NOT_FOUND", "FAILURE", "NO_PERMISSION"_.

As an example:

```php
[
    13 => "SUCCESS",
    18 => "CONTACT_NOT_FOUND",
    101 => "DUPLICATE"
]
```

# Remove Tag

The method `removeTag` will remove a specific tag from a contact.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::contact()->removeTag(int $contact_id, int $tag_id);
```

# Remove Tags

The method `removeTags` will remove an array of tag from a contact.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::contact()->removeTags(int $contact_id, array $tag_ids);
```

# List Emails

The emails method retrieves a list of all the emails that have been sent to the contact.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::contact()->emails(int $contact_id, [
    'email' => ?string,
    'limit' => ?int,
    'offset' => ?int,
]);
```

This method accepts different optional parameters, to query on:

-   `email` is the optional email address to query on.
-   `limit` is the amount of emails to return, it defaults to 1000.
-   `offset` is the first item that starts the set, it defaults to 0.

# Create Email

The create Email method creates the record of an email sent to a contact.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::contact()->createEmail(int $contact_id, [
    'clicked_date' => ?datetime,
    'contact_id' => ?int,
    'headers' => ?string,
    'html_content' => ?string,
    'opened_date' => ?datetime,
    'original_provider' => ?string, //ENUM GOOGLE, UNKNOWN or INFUSIONSOFT
    'original_provider_id' => ?string,
    'plain_content' => ?string,
    'provider_source_id' => ?string,
    'received_date' => ?datetime,
    'sent_date' => ?datetime,
    'sent_from_address' => ?string,
    'sent_from_reply_address' => ?string,
    'sent_to_address' => string, //required
    'sent_to_bcc_address' => ?string,
    'sent_to_cc_address' => ?string,
    'subject' => ?string,
]);
```

It returns the email model of the created email record, you can read more [on the email documentation page](/docs/api/v1/email).

# List Credit Cards

This method lists all the credit cards of the specific contact.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::contact()->listCreditCards(int $contact_id);
```

It returns an array with all the credit cards, which are objects with the following attributes

```php
[
    'card_number' => string,
    'cart_type' => string,
    'id' => int,
    'validation_status' => string,
]
```

# Create Credit Card

To create a new card you can use the following facade method:

```php
use KeapGeek\Keap\Facades\Keap;

Keap::contact()->createCreditCard(int $contact_id, [
    'address' => ?object,
    'card_number' => ?string,
    'card_type' => ?string,
    'consent_type' => ?string, //Enum: RECURRING_CONSENT, IMPLICIT_CONSENT, EXPLICIT_CONSENT, NO_CONSENT
    'email_address' => ?string,
    'expiration_month' => ?string,
    'expiration_year' => ?string,
    'maestro_issue_number' => ?string,
    'maestro_start_date_month' => ?string,
    'maestro_start_date_year' => ?string
    'name_on_card' => ?string,
    'verification_code' => ?string,
]);
```

All the parameters are optional. Only `consent_type` is an enum whose value are: _RECURRING_CONSENT_, _IMPLICIT_CONSENT_, _EXPLICIT_CONSENT_ and _NO_CONSENT_.

# Insert UTM

The method `insertUTM` adds the UTM to a specific form and contact.

```php
use KeapGeek\Keap\Facades\Keap;

Keap::contact()->insertUtm(
    int $contact_id,
    string $keap_source_id,
    [
        'utmCampaign' => string,
        'utmContent' => string,
        'utmMedium' => string,
        'utmSource' => string,
        'utmTerm' => string,
    ]);
```

The last array items are optional and not all of them are required.

It will return an array with Utms id and all the previous information.
