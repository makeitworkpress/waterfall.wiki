Basically, all the configurations of Waterfall describe the post types being registered, the scripts being enqueued and the custom fields being added. This is stored in one large multidimensional object.

Because Waterfall uses this [single configuration class](https://github.com/makeitworkpress/wp-config) to store its configurations, you can very easily perform adaptations in these settings and register new post types, enqueue new scripts or add new custom fields. 

## Accessing the Waterfall Instance
By accessing the Waterfall Instance, you can modify most of the configurations for Waterfall. This can be done in the following way:
```php
$waterfall = Waterfall::instance();
```

Subsequently, you can execute the add method on this instance to add new configurations. If you add data which match the existing array of configurations, those two are merged in a multidimensional way. 
```php
$waterfall->config->add( string $key, array $configurations );
```

The add method supports the following keys to add custom content:

| Key | Description | 
| ---- | ----------- | 
| ``'elementor'`` | Accepts an array with Custom Elementor Widget Class names. |
| ``'enqueue'`` | Accepts an array with custom scripts or styles. |
| ``'options'`` | Accepts an array to add custom fields to option pages, posts, users, terms or the customizer. |
| ``'register'`` | Accepts an array with configuration for the registration of custom post types, taxonomies, image sizes, sidebars and widgets, |
| ``'routes'`` | Adds an array of custom rewrite rules with matching templates, to set-up custom template routing. |

To see how these arrays are set up, examples are given below.

## Registering new Post Types, Taxonomies, Sidebars or Widgets

For the specific details on the build-up of this configuration array, the WP Register repository may be checked.

## Adding new Options or Option Pages, Customizer Fields or Custom Fields

For the specific details on the build-up of this configuration array, the WP Custom Fields repository may be checked.

## Enqueuing new scripts or styles

For the specific details on the build-up of this configuration array, the WP Enqueue repository may be checked.

## Registering new Elementor Widgets

For the specific details on the build-up of this configuration array, the WP Enqueue repository may be checked.

There is also a global filter available to change any of the configurations load by the Waterfall Theme, namely ``'waterfall_configurations'``. Please note that this filter is executed on two separate points, namely within the ``after_setup_theme`` hook with a priority of 10 and directly.