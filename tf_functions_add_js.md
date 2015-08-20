Provides a wrapper for drupal_add_js.  Note that it will only look for a file named $module.js but will do so in both the module and current theme. Loads Javascript using a file saved anywhere in the active theme directory  and if not found using $module.js saved anywhere in the calling $module directory.

This function was created because `drupal_add_js` will only look in a specific directory.  Using `tf_functions_add_js` allows a module to have a default JS file that can be overridden by the theme.

See: https://api.drupal.org/api/drupal/includes%21common.inc/function/drupal_add_js/7

> #### param string module
> The name of the module that needs Javascript loaded.  Do not include the extension.  This will be converted to $data paramater for drupal_add_js
>
> #### param array options
> This will be passed as the $options parameter for drupal_add_js.  See the documentation for that function for valid values.
>
> #### return array
> The current array of JavaScript files, settings, and in-line code, including Drupal defaults, anything previously added with calls to drupal_add_js(), and this function call's additions.

# Usage
This function works very similarly to `drupal_add_js`.  Simply use the module name instead of the path as described in the `drupal_add_js` documentation.  This will add a reference to a JavaScript file that will be added to the page and that will be cached if the page is cached.  Using the `group` setting gives reasonable control over the loading order.

## Example
```php
tf_functions_add_js  ('module_name', array(
	'type' => 'file',
	'group' => JS_DEFAULT
));
```
Note that `drupal_add_js` includes a number of options, including a weight option to give fine-grained control of load order.  In this example the JavaScript file `module_name.js` is added to the JS_DEFAULT group which is recommended for module-layer JavaScript.

# Notes
* It is not possible to load any JavaScript file with this function since it uses the module name to determine the path to the module when searching for the file.  
* The `type` option must always be set to file or left blank as file is the default