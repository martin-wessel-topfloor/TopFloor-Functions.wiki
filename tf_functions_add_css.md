Provides a wrapper for drupal_add_css.  Note that it will only look for a file named $module.css but will do so in both the module and current theme. Loads CSS styles using a file saved anywhere in the active theme directory and if not found using $module.css saved anywhere in the calling $module directory.

Using this function to load CSS files allows a module to include a base CSS file that can be replaced by a CSS file included in the theme.  CSS files can be created from a source SASS file if desired.

See: https://api.drupal.org/api/drupal/includes%21common.inc/function/drupal_add_css/7

> #### param string module
> The name of the module that needs Javascript loaded.  Do not include the extension.  This will be converted to $data paramater for drupal_add_css.
>
> #### param array options
> This will be passed as the $options parameter for drupal_add_css.  See the documentation for that function for valid values.
>
> #### return array
> An array of queued cascading stylesheets

# Usage
Since this function is a wrapper for `drupal_add_css` the optional values for `options` are the same.  Simply use the module name instead of the path as described in the `drupal_add_css` documentation.  This will add a reference to a CSS file that will be added to the page and that will be cached if the page is cached.  Using the `group` setting gives reasonable control over the loading order.
## Example
```php
tf_functions_add_css  ('module_name', array(
  'type' => 'file',
  'group' => CSS_DEFAULT
));
```
Note that `drupal_add_css` includes a number of options, including a weight option to give fine-grained control of load order.  In this example the CSS file `module_name.css` is added to the CSS_DEFAULT group which is recommended for module-layer CSS.
# Notes
* This function can only load CSS files associated with modules as it uses the passed module name to find the module path.
* The `type` option must always be set to file or left blank as file is the default