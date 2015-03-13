## Tutorials
### Displaying Forms
While all other form types get displayed automatically, this is not the case with `theme` form type. For displaying them, we have a few ways available:

* **Using Shortcode:** Use the cfb_form shortcode to display a `theme` form type anywhere on your site. It accepts an already registered form name as argument. 

```
[cfb_form name="registered_theme_form_name"]
```

* **Using `the_form()` method:** Alternatively, you can edit your theme's template files to directly call the `the_form()` method that will display the complete form.
```
if ( $form = c7_form_builder()->get_form( 'registered_theme_form_name' ) ) {
    $form->the_form();
}
```

### Retrieving Form Field Values
C7 Form Builder has `get_raw_value()` and `get_value()` methods for retrieving form field values. While the `get_raw_value()` retrieves current field value without applying filters, the `get_value()` retrieves current field value after applying sanitization filters. 

Example:
```
if( $form = c7_form_builder()->get_form( 'registered_form_name' ) ) {
    $raw_value = $form->get_field('field_name')->get_raw_value(); // Unfiltered value
    $value     = $form->get_field('field_name')->get_value(); // Sanitized value
}
```

**Important:** A form MUST be registered prior of retrieving its field values to utilize the above-mentioned methods. Also, for repeatable fields return value is ALWAYS an array of values.


### Including C7 Form Builder in your plugin or theme
Coming soon...
