# Routes.php

This file is central to how laravel responds to requests to the server.

Laravel 5.2 added functionality to the routes file to allow restricted access to certain features in different routes, called middleware groups.

One of the most important and commonly accessed features is the `Auth::user()` command to get the currently logged in user model.

Access to the Auth facade is only available to routes within the **web middleware group**. All routes must be part of this group. An example is shown below:

`Route::group(['middleware' => ['web']], function () { **routes go here** });`

