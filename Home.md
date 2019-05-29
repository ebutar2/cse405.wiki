Assignment 3: (April 23, 2019)
Laravel:
Laravel is web application framework, using tasks such as authentication, routing, sessions, and caching.  Laravel is used as a more simple framework compared to others out there.  Laravel is accessible, yet powerful, providing tools needed for large, robust applications; control container, expressive migration system, tightly integrated unit testing support.

Installation:
	- Composer
		- composer is needed to manage its dependencies
		- composer.phar or use windows installer

		- composer global require "laravel/installer=~1.1"
		- type command - laravel new "filename"

Server Requirements:
	- PHP >= 5.4
	- MCrypt PHP Extension

Configuration:
	- set a key
	- app/config/app.php to find config folder

Assignment 4: (April 30, 2019)
Routing:
	- requests = routes
	- routing routes to the associated controller

Basic Routing
	- registered within app/routes.php

Basic GET Route:
Route::get('/', function()
{
    return 'Hello World';
});

Basic POST Route:
Route::post('foo/bar', function()
{
    return 'Hello World';
});

Registering A Route For Multiple Verbs:
Route::match(array('GET', 'POST'), '/', function()
{
    return 'Hello World';
});

Registering A Route Responding To Any HTTP Verb:
Route::any('foo', function()
{
    return 'Hello World';
});

URL to Route
$url = URL::to('foo');

Route Parameters:
Route::get('user/{id}', function($id)
{
    return 'User '.$id;
});

Route Filters:
	- limit access to a given route
	- good for areas of the site that need authentication
	- filters: auth, auth.basic, guest, csrf
	- located app/filters.php file

Defining a Route Filter:
Route::filter('old', function()
{
    if (Input::get('age') < 200)
    {
        return Redirect::to('home');
    }
});

Attaching A Filter To A Route:
Route::get('user', array('before' => 'old', function()
{
    return 'You are over 200 years old!';
}));

Attaching A Filter To A Controller Action:
Route::get('user', array('before' => 'old', 'uses' => 'UserController@showProfile'));

Attaching Multiple Filters To A Route:
Route::get('user', array('before' => 'auth|old', function()
{
    return 'You are authenticated and over 200 years old!';
}));

Pattern Based Filters:
	- applies to an entire set of routes based on their URI
Route::filter('admin', function()
{
    //
});

Route::when('admin/*', 'admin');

Filter Classes:
Registering A Class Based Filter
Route::filter('foo', 'FooFilter');

Named Routes:
	- make regerring to routes when generating redirects
Route::get('user/profile', array('as' => 'profile', function()
{
    //
}));

Route Groups:
	- apply filters to a group of routes
Route::group(array('before' => 'auth'), function()
{
    Route::get('/', function()
    {
        // Has Auth Filter
    });

    Route::get('user/profile', function()
    {
        // Has Auth Filter
    });
});

404 ERRORS:
	- App::abort(404);

Assignment 5: (May 7, 2019)
Requests & Input:

Basic Input:
	- user input

Retrieving An Input Value
$name = Input::get('name');

Retrieving A Default Value If The Input Value Is Absent
$name = Input::get('name', 'John');

Determining If An Input Value Is Present
if (Input::has('name'))
{
    //
}

Getting All Input For The Request
$input = Input::all();

Getting Only Some Of The Request Input
$input = ::only('username', 'password');

$input = Input::except('credit_card');

Cookies:
 - All cookies created by the Laravel framework are encrypted and signed with an authentication code, meaning they will be considered invalid if they have been changed by the client.

Retrieving A Cookie Value:
$value = Cookie::get('name');

Attaching A New Cookie To A Response:
$response = Response::make('Hello World');

$response->withCookie(Cookie::make('name', 'value', $minutes));

Creating A Cookie That Lasts Forever:
$cookie = Cookie::forever('name', 'value');

Old Input:
	- You may need to keep input from one request until the next request. For example, you may need to re-populate a form after checking it for validation errors.

Flashing Input To The Session:
Input::flash();

Flashing Only Some Input To The Session:
Input::flashOnly('username', 'email');

Input::flashExcept('password');

redirect with previous page:
return Redirect::to('form')->withInput();

return Redirect::to('form')->withInput(Input::except('password'));

Retrieving Old Data:
Input::old('username');

Files:
Retrieving An Uploaded File:
$file = Input::file('photo');

Request Information:
Retrieving The Request URI:
$uri = Request::path();

Retrieving The Request Method:
$method = Request::method();

if (Request::isMethod('post'))
{
    //
}

Determining If The Request Path Matches A Pattern:
if (Request::is('admin/*'))
{
    //
}

Get The Request URL:
$url = Request::url();

Assignment 6: (May 14, 2019)
Views & Responses
Basic Responses:
Route::get('/', function()
{
    return 'Hello World';
});

Creating Custom Responses:
$response = Response::make($contents, $statusCode);

$response->header('Content-Type', $value);

return $response;

Redirects:
return Redirect::to('user/login');

Returning A Redirect With Flash Data:
return Redirect::to('user/login')->with('message', 'Login Failed');

Returning A Redirect To A Named Route:
return Redirect::route('login');

Returning A Redirect To A Named Route With Parameters:
return Redirect::route('profile', array(1));

Returning A Redirect To A Named Route Using Named Parameters:
return Redirect::route('profile', array('user' => 1));

Returning A Redirect To A Controller Action:
return Redirect::action('HomeController@index');

Returning A Redirect To A Controller Action With Parameters:
return Redirect::action('UserController@profile', array(1));

Returning A Redirect To A Controller Action Using Named Parameters
return Redirect::action('UserController@profile', array('user' => 1));

Views:
	- Views typically contain the HTML of your application and provide a convenient way of separating your controller and domain logic from your presentation logic
	- stored in app/views

<!-- View stored in app/views/greeting.php -->

<html>
    <body>
        <h1>Hello, <?php echo $name; ?></h1>
    </body>
</html>

Route::get('/', function()
{
    return View::make('greeting', array('name' => 'Taylor'));
});

Passing Data To Views:
// Using conventional approach
$view = View::make('greeting')->with('name', 'Steve');

Passing A Sub-View To A View:
$view = View::make('greeting')->nest('child', 'child.view');

$view = View::make('greeting')->nest('child', 'child.view', $data);

<html>
    <body>
        <h1>Hello!</h1>
        <?php echo $child; ?>
    </body>
</html>

Determining If A View Exists:
if (View::exists('emails.customer'))
{
    //
}

View Composers:
	- View composers are callbacks or class methods that are called when a view is rendered
	- If you have data that you want bound to a given view each time that view is rendered throughout your application, a view composer can organize that code into a single location
	- function as view models or presenters

Defining A View Composer
View::composer('profile', function($view)
{
    $view->with('count', User::count());
});

Defining Multiple Composers
View::composers(array(
    'AdminComposer' => array('admin.index', 'admin.profile'),
    'UserComposer' => 'user',
    'ProductComposer@create' => 'product'
));

View Creators:
	- similar to composers, except they are fired immediately when the view is instantiated
	- use creator method

View::creator('profile', function($view)
{
    $view->with('count', User::count());
});

Special Responses:
Creating A JSON Response:
return Response::json(array('name' => 'Steve', 'state' => 'CA'));

Creating A File Download Response:
return Response::download($pathToFile);

return Response::download($pathToFile, $name, $headers);

Assignment 7: (May 21, 2019)
Controllers
Basic Controllers:
	- group related route logic into a class, as well as take advange of more advanced framework features
	- stored app/controllers

class UserController extends BaseController {

    /**
     * Show the profile for the given user.
     */
    public function showProfile($id)
    {
        $user = User::find($id);

        return View::make('user.profile', array('user' => $user));
    }

}

Controller Filters:
	- Filters may be specified on controller routes similar to regular routes

Route::get('profile', array('before' => 'auth',
            'uses' => 'UserController@showProfile'));

Implicit Controllers:
	- allows you to easily define a single route to handle every action in a controller
Route::controller('users', 'UserController');

RESTful Resource Controllers:
	- Resource controllers make it easier to build RESTful controllers around resources

Actions Handled By Resource Controller
Verbs		Path	Action				Route 	Name
GET			/resource					index	resource.index
GET			/resource/create			create	resource.create
POST		/resource					store	resource.store
GET			/resource/{resource}		show	resource.show
GET			/resource/{resource}/edit	edit	resource.edit
PUT/PATCH	/resource/{resource}		update	resource.update
DELETE		/resource/{resource}		destroy	resource.destroy

Handling Missing Methods:
	- a catch-all method may be defined which will be called when no other matching method is found on a given controller
	- _call

Defining A Catch-All Method
public function missingMethod($parameters = array())
{
    //
}