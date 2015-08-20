Creates an <img> tag formatted to work with Foundation's Interchange Javascript library.  This creates a responsive image in a theme using Foundation.

See: http://foundation.zurb.com/docs/components/interchange.html

> #### param string image_uri
> the path to the image using Drupal's URI format; usually the URI element in Drupal image array
>
> #### param string large_style
> The machine name of the image style that will be used to generate an image that will be used at Foundation's large size and above
>
> #### param string medium_style
> The machine name of the image style that will be used to generate an image that will be used at Foundation's medium size
>
> #### param string small_style
> The machine name of the image style that will be used to generate an image that will be used at Foundation's small size
> 
> #### return string
> A properly formatted <img> tag that includes all the Foundation Interchange markup.

# Usage
This function is a shortcut to creating valid Foundation Interchange HTML.  If Interchange is not available the markup will still be generated but no image will appear.

The original image reference needs to be an valid URI, as Drupal's image_style_url is used to generate the images based on the settings in the relevant image style.

## Example
```php
$image_html   = tf_functions_make_interchange (
                  $image_uri,
                  $large_thumb_style,
                  $medium_thumb_style,
                  $small_thumb_style
                );
```
Results in `$image_html` being set to:
```html
<img data-interchange="[/path/to/default.jpg, (default)], [/path/to/bigger-image.jpg, (large)]">
<noscript><img src="/path/to/default.jpg"></noscript>
```
# Notes
* No error checking is performed, if the settings are invalid or missing the function will return mal-formed or invalid markup.
* Foundation and Interchange must both be active for an image to show.