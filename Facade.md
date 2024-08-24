
# The Keap Facade

Everything simply through the **Keap Facade**.

**Keap** is a software that **has many different services** inside its app.

You have the contacts, the tagging system, the automations, the emails and so on. 

I will refer as these different aspects of the software as services.

Each of these **services is responsible for their functionality**, and has its own implementation with different API rules.

For this reason, the Keap API keeps evolving and each month a new feature is implemented by their team.

This package offers a Facade to address the challenges posed by evolving APIs and the various systems that constitute the services. 

The **Keap Facade provides a unique interface** to manage both the API v1 and v2. 

The Facade allows you to manage multiple API entry points, each corresponding to a different service, through a single class.

All the methods or entrypoints, as their are called by the official docs, have always the same structure.

```php
Keap::SERVICE()->REQUEST();
```

The Keap Facade allows to choose a service and then choose the request to execute on that service.

First of all let's import the the facade:

```php
use KeapGeek\Keap\Facades\Keap;
```

### Quick and dirty

**If you will use the Keap API in different parts of your Laravel application**, and you do not want to keep importing the facade in each file you can do the following:

- Go to the `config/app.php` file
- Scroll to the bottom and look for the `alias` section
- Add the following line:

```php
'aliases' => Facade::defaultAliases()->merge([
    'Keap' => KeapGeek\Keap\Facades\Keap::class,
])->toArray(),
```

This little piece of code will ensure that each time you call the Keap class, the Facade of the Laravel Keap class will be called, without needing to use the import each time in each file.

## Testing the Facade

Before we can use the Facade, make sure you have logged in and authenticated, so you can access the Keap API, if you do not know how to do it, [look at this page](/get-started).

As a first use of the Keap, simply go to the `routes/web.php` and add the following route: 

```php
use KeapGeek\Keap\Facades\Keap;

Route::get('/test-keap', function() {
    dd(Keap::contact()->list());
});
```

If you are using a brand new app, like a [Sandbox App](/get-started/keap-setup#creating-a-sandbox-app), probably the result will be an empty array. 

In that case, open the app and add some dummy contacts.

The results will look something like this:
```js
[
    0 => array:16[>],
    1 => array:16[>],
    2 => array:16[>],
    3 => array:16[>],
]
```

What I want to show is that the Keap Facade takes as a first method the service that is going to be called, and as a second method what request you want to make.

In the service you can ask if you want to make a request using the v1 or v2 API.

Since at the moment, the v2 API is not completed yet, **all the requests will be handled using the REST API v1**. 

Unless specified otherwise.

### Why do you care about which API is going to be used?

The two Apis have different requirements and implementations. 

The main reason for API v2 is to fix some problems that have been introduced due to the architecture of the API v1.

To call the API v2, you can simply use: 

```php
Keap::contact('v2')->list();
```

The method syntax as simple as possible, closest to Laravel and consistent between the two API versions.

But the two versions have different arguments therefore, they have been separated.

## API Requests

Each time you call the Facade, one or more HTTP requests will be executed.

So **try to minimize the number of calls to the facade**. 

You will improve your site performance and load time.

In case of repeated requests, especially with methods like `find`, or `list`, you can set up a cache to store the results. 

The **cache is already implemented in Laravel Keap**, and you can set the duration in the `config/keap.php` file, look for the *cache_duration* key:

```php
[
    'cache_duration' => # Duration in seconds
]
```

If you set it to zero, nothing will be cached.

By enabling the caching of GET requests, you can improve the response times of requests for resource data that were previously requested.

When caching is enabled, the data is retrieved from the Laravel server and not from the Keap server.

Since all Keap data is dynamic content, my suggestion is to use a limited amount in the range of some minutes.

### How do I know if a request is being cached?

If the request is reading data, like with methods like `list` or `find`, **it is going to be cached**.

If it is writing, updating or deleting data. 

The output will not be cached.

## Failing Requests

It may happen, and happens often, that a single HTTP request to the API server fails.

I personally observed server failures for around 1% of the calls.

For this reason, before throwing an error, Laravel Keap has a built-in retry function, that **in case of server error, it automatically retries**.

The settings can be also found in the config file. [See the config documentation](/docs/config).

In the file you will find two different keys:
```php
[
    'retry_times' => 5
    'retry_delay' => 50
]
```

The `retry_times` is the number of times to retry before giving up and throwing an exception.

The `retry_delay` is the milliseconds to delay the next requests.

**Feel free to tinker around with these settings, but be careful**.

These are the options I found most adequate. Usually a second call is enough to be accepted by the server.


## Back to the Facade

In these few lines, I wanted to explain how the Facade works on a really simple level.

Try some other commands, and test their outputs. 

```php
use KeapGeek\Keap\Facades\Keap;

// To access the contact list
Keap::contact()->list();

//To access the campaigns
Keap::campaign()->list();

//To retrieve information about the current authenticated user
Keap::oath()->user();
```

Try to experiment around and `dd` the different services and methods.

If you want to see the catalogue of all the available services of the API v1 and v2, [visit the documentation](/docs).

If instead you want to know more about the config file, [visit the config page](/docs/config).

In the next section we will talk about Keap Models and the API response.
