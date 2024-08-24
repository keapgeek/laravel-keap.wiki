# Installation

Here are the instruction on how to install and setup the Laravel Keap package:

## Prerequisites

Laravel Keap requires the following to run:

-   PHP 8.1+
-   Laravel v10.0+

## Installation

You can install the Package by running the following commands in your Laravel project directory.

First, install the repository via composer

```bash
composer require keapgeek/laravel-keap
```

Afterwards, run the install command via Artisan to publish the configuration

```bash
php artisan keap:install
```

In the `.env` file you can add the following lines:

```
KEAP_CLIENT_KEY=
KEAP_CLIENT_SECRET=
```

## Next Step

The package has been successfully set up. Now, you can move to the next step where we will create the Api Keys to be added to the env file.
