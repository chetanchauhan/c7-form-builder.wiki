## What is C7 Form Builder?
C7 Form Builder provides an easy to use and powerful API allowing you to build even complex forms with ease. Using this plugin, you can create custom meta boxes, custom user profile fields, custom taxonomy fields,  setting pages or even contact forms. With C7 Form Builder, you are not limited to either frontend forms or admin forms as with other WordPress form builder plugins. 

### Features
* Redirect to a custom WordPress page or a URL after successful submission.
* Break large forms into tabs.
* Inbuilt repeatable field support. Dynamically add or remove all the bundled field types excluding hidden, select and submit field types as repeatable field support is removed intentionally from them.
* Sortable Fields - drag and drop all the repeatable fields to change the order.
* Compatible with any CSS framework like Bootstrap, Foundation, etc.
* Using field storage types, save form fields anywhere you want.
* Create and register new form types, field types, form view types, field view types, and storage types.
* Easy to extend and customize.
* and much more.

## Installation
### From your WordPress dashboard
1. Visit 'Plugins > Add New'
2. Search for 'C7 Form Builder'
3. Activate C7 Form Builder from your Plugins page.

### From WordPress.org
1. Download the C7 Form Builder plugin
1. Upload `c7-form-builder` to the `/wp-content/plugins/` directory
1. Activate the plugin through the \'Plugins\' menu in WordPress

## Creating a Form
To build forms with C7 Form Builder, you will need to register them using `cfb_register` action hook which automatically gives you access to an instance of [`CFB_Main`](https://github.com/chetanchauhan/c7-form-builder/blob/master/includes/class-cfb-main.php) class containing `register_form()` method. Ideally, all the form registration should be done from within this action hook to ensure your newly registered form works without any issue and is compatible with the future version of this plugin.

Here's a basic example of registering a form:
```
add_action( 'cfb_register', 'my_prefix_cfb_register_form' );
function my_prefix_cfb_register_form( $cfb ) {

	// Register all of your forms here
	$cfb->register_form( 'my_prefix_form_name', 'theme', array(
			'title'  => __( 'Form Title', 'text-domain' ),
			'fields' => array(
				// Declare as many fields as you want using the below format.
				'text_field_name' => array(
					'type'  => 'text', // Required. One of the valid registered field type.
					'label' => __( 'Text Field Label', 'text-domain' )
				),
				'submit_field_name' => array(
					'type' => 'submit'
				),
			),
		)
	);
}
```

This creates a theme form type uniquely identified as my_prefix_form_name with a simple text field named as field_name and a submit button for submitting the form. 

Also, there are many more arguments you can pass to the `register_form()` method other than the ones passed in the above example. To see the full list of arguments you can pass to it, see the form type class reference. Basically, you can pass any arg matching the name of class property (except for properties prefixed with an underscore).

**Note**: You may also see the [`CFB_Core`](https://github.com/chetanchauhan/c7-form-builder/blob/master/includes/abstracts/class-cfb-core.php) class that is the base for all forms, fields, storage and view types providing the args handling functionality for better understanding of how args are assigned.

##Basic Usage Example
See [cfb-example-usage.php](https://gist.github.com/chetanchauhan/26535a5134a7adb2ade4#file-cfb-example-usage-php).
