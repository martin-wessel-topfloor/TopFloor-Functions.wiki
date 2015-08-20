# Why JSON?
Why use a JSON file when Drupal already provides a mechanism for users to enter settings for modules? 
* **Portability**: When a module is used on many sites it often require the same or very similar settings.  A JSON file can be included with the module and have default settings ready to go.
* **Visibility**: Using the `tf_functions_load_json` function allows a default JSON file to be included with the module, but a template-specific file to be added to a template.  A front end developer unfamiliar with Drupal can still manage modules in a central location.
* **Accountability**: A JSON file can be version controlled and changes can be tracked.
* **Familiarity**: While XML and YAML are more common (although not exclusive) with server languages, JSON is fairly universal and should be understandable by both front end and server side developers.

And finally, given a desire that changes can be made without accessing the database and a personal preference for the JSON syntax, JSON was chosen.  That doesn't mean that reading YAML files can't be added in the future, Drupal 8 seems to have a YAML processor and PHP has one as well.  It is also possible to use Drupal's module form to allow settings and collect information, so a JSON file could be used in parallel to define default settings for the module or block form.