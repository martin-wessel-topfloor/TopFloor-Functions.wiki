# Top Floor Functions
This module provides several functions that can be called by other modules to perform basic tasks.

## tf_functions_load_json
Takes the name of a module, loads a JSON file named module.json in the active template directory or the module directory, and then uses Drupal's `variable_set` command to store the data as an array named `module_settings`.

## tf_functions_make_interchange
Given the URI of an image and the machine names of image styles for the small, medium, and large versions of the image returns a `<img>` tag that works with Foundation's Interchange.

## tf_functions_add_js
Given a module name and data options searches the active template and then the module directory for a JavaScript file named module.js and uses `drupal_add_js` to add the file to the page.

## tf_functions_add_css
Given a module name and data options searches the active template and then the module directory for a CSS file named module.css and uses `drupal_add_css` to add the file to the page.

## tf_functions_field_get_items_value
Parse through a field's values and return an array of the values of a single key:value pair.  Uses Drupal's field_get_items to get raw values.

## _tf_functions_get_file_path
An internal function that when given a module name and file type, searches the active theme and module folder for a file named $module.$type. Returns file path for a file saved anywhere in the active theme directory and if not found saved anywhere in $module. directory.
