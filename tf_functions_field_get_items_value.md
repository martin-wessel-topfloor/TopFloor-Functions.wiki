Parse through a field's values and return an array of the values of a single key:value pair.  Uses Drupal's field_get_items to get raw values.

See: https://api.drupal.org/api/drupal/modules%21field%21field.module/function/field_get_items/7

> #### param string entity
> The entity type, usually node but can be any valid entity
>
> #### param array $data
> The entity containing the data to be retrieved
>
> #### param string field_name
> The machine name of the field contontaining the data to be retreived
> 
> #### param string value_key
> The key to the value that should be returned
> 
> #### return array
> An array of values, or an empty array if the field has no value.
> Note: May be a single element array if the target field is a single value
