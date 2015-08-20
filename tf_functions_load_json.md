Loads JSON file named $module.json, using a file saved anywhere in the active theme directory and if not found using $module.json saved anywhere in the calling module directory.  The file is parsed with PHP's json_decode command (as an array) and then saved using drupal's variable_set command as an array under the $module_settings key.  No error checking other then file availability and well formed JSON is performed.  

Standard comments are supported (and will be removed before converting to JSON):
* Use /* ... */ to comment a block
* Use // to comment to the end of a line

See: http://php.net/manual/en/function.json-decode.php 

See: https://api.drupal.org/api/drupal/includes%21bootstrap.inc/function/variable_set/7

> #### param string module
> The name of the module that needs JSON loaded. Do not include the file extension
> 
> #### return bool
> * False indicates that there was an error loading the JSON,
> * True indicates that the JSON file was loaded, parsed, and saved

# Usage
This function should be called in `hook_init`, although it could be called anywhere in a module.  Calling from `hook_init` will ensure that settings will be available elsewhere in the module.  To get the results, use Drupal's `variable_get($variable)` where `$variable` is the module name followed by `_settings`.

## Example
```php
function my_module_init() {
  tf_functions_load_json('my_module');
}
...
function my_module_function() {
  $settings = variable_get('my_module_settings');
}
```
`$settings` is now an array with the values from the JSON file.

# Notes
* Because this function uses Drupal's `variable_set` command, it is possible for modules to access (and potentially change) other module's settings.  This is discouraged, however, as the availability of the settings cannot be guaranteed during execution.  An enhancement is planned that will expose a Drupal alter hook just before the JSON array is saved, thus allowing a safe mechanism to alter the values.
* While the convention is to use the name of the module as the key, it is possible to load any JSON file as long as it follows the convention of `filename.json`.  In that case the usage would be `tf_functions_load_json('any_json_file')` and to access the values the usage would be `$settings = variable_get('any_json_file_settings')`.
* Because `variable_set` stores the values in the database, if caching is turned on it may be necessary to flush the caches before any changes to the JSON files are registered