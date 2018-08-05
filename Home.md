# Welcome to the wp-rest-api-extender wiki!


***
## This plugin is a wrapper for WordPress Rest Api.
**Current release v1.0.0**  
### Requirements:    
1. Composer  
2. PSR-4  
3. WordPress 4.9.x or latest  
4. PHP5.6 or latest  
5. WP Rest API v2(https://wordpress.org/plugins/rest-api/)  
6. Your plugin must be in PSR-4 Coding Standard

### Installation:  
1. Install this package using composer: `composer require crazymeeks/wp-rest-api-extender`  
2. After install type: `composer dump-autoload --optimize`  

### Usage:  
1. Use the two classes
```php
<?php
use Crazymeeks\WP\Foundation\Route\WPRoute;
use Crazymeeks\WP\Foundation\WPRestExtender\Extender;
```
2. Instantiate WPRoute and define your routes  
```php
<?php

/**
 * Plugin Name: Awesome Plugin
 * Plugin URI: https://yourdomain.com
 * Description: An awesome plugin for wordpress that do nothing
 * Version: 1.0.0
 * Author: Author name
 * Author URI: https://yourdomain.com
 * License: GPL2
 */
defined( 'ABSPATH' ) or die();

require __DIR__ . '/vendor/autoload.php';

use Crazymeeks\WP\Foundation\Route\WPRoute;
use Crazymeeks\WP\Foundation\WPRestExtender\Extender;

// make sure to call this
add_action('plugins_loaded', 'bootstrap');

function bootstrap(){
    $route = new WPRoute();

   // define your routes like this
   $route->group(['prefix' => 'myplugin/v1', 'namespace' => 'MyPluginNameSpace'], function($route){
      $route->get('/users', 'User@method');
   });

   // pass the route to the Extender
   new Extender($route);
}
```
User class:  
```php
// The User class
namespace MyPluginNameSpace;

class User
{
   public function method(\WP_REST_Request $request)
   {
        return new \WP_REST_Response('success', 200);
   }
}
```  
**Your route's endpoint is: /wp-json/myplugin/v1/users**  

### You can also do multiple groups:  
```php
$route->group(['prefix' => 'myplugin/v1', 'namespace' => 'Mock\Route'], function($route){
	$route->group(['prefix' => 'users'], function($route){
		$route->group(['prefix' => 'nextlevel'], function($route){
			$route->get('/author', 'Author@getRoute');
			$route->get('/anotherauthor', 'Author@getRoute');
		});
	});

	$route->get('/author', 'Author@getRoute');
	$route->get('/anotherauthor', 'Author@getRoute');
});
```
### Route Parameters
```php
<?php
$route->get('/author/(?P<id>[a-zA-Z-0-9]+)', 'Author@getRoute');
```
You can catch this in `getRoute()` method using `get_param()` of `WP_REST_Request` class. `get_param()` also work with `POST request`.
```php
class Author
{
     public function getRoute(\WP_REST_Request $request)
     {
             // Get the id
             $id = $request->get_param('id');
     }
}
```
To get all request parameters, use `get_params()`.  
### Routes method supported:  
post, put, delete, & patch  

### Whitelisting  
By default, this plugin automatically whitelisted all of your defined routes and blocked all remaining routes.  
If you wish to whitelist additional routes, just call `whiteList()` method.  
This method accepts an array of routes to be whitelisted. See usage below:  
```php
<?php
$route->group(['prefix' => 'myplugin/v1', 'namespace' => 'Mock\Route'], function($route){
     $route->get('/author', 'Author@getRoute');
     $route->get('/anotherauthor', 'Author@getRoute');
});

// the whitelisted routes
$route->whiteList(['wp/v2/users', 'wp/v2/posts']);
```