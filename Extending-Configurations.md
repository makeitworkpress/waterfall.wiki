The configurations of Waterfall describe what the theme registers and adds: the scripts and styles that are enqueued, the post types, taxonomies, sidebars, menus and image sizes that are registered, the Elementor widgets and the options page, customizer settings and meta boxes. They are stored in a single configuration object from [WP Config](https://github.com/makeitworkpress/wp-config), so child themes and plugins can add to them or change them.

The default configurations are found in the `configurations` folder of the theme and in the `configure` method of `classes/class-waterfall.php`.

## When to add configurations
The configurations are executed on the `after_setup_theme` hook, with priority 10. Add your configurations before that, on `after_setup_theme` with a lower priority, such as 5. This also makes sure that the classes of the parent theme are loaded when your code runs, because the functions.php of a child theme is loaded before the functions.php of Waterfall.

```php
add_action('after_setup_theme', function() {

    $waterfall = Waterfall::instance();

    // Add your configurations here, as shown below
    $waterfall->config->add( 'register', [/* ... */] );

}, 5);
```

The [Waterfall child theme](https://github.com/makeitworkpress/waterfall-child) uses the same approach. The examples below are all placed within such a function.

## Adding configurations
The `config` property of the Waterfall instance is a `MakeitWorkPress\WP_Config\Config` object. Its `add` method adds configurations to one of the configuration keys:

```php
$waterfall->config->add( string $type, array $configurations );
```

If the key already has configurations, both are merged: values with named keys are merged recursively and replace existing values, and values with numeric keys are appended. This means you can add a field to an existing section by using the same keys.

Waterfall executes the following keys:

| Key | Description |
| ---- | ----------- |
| `'elementor'` | An array with the class names of custom Elementor widgets. |
| `'enqueue'` | An array with scripts and styles to enqueue, executed by [WP Enqueue](https://github.com/makeitworkpress/wp-enqueue). |
| `'options'` | An array with options pages, meta boxes and customizer settings, executed by [WP Custom Fields](https://github.com/makeitworkpress/wp-custom-fields). |
| `'register'` | An array with post types, taxonomies, sidebars, widgets, menus, image sizes and blocks to register, executed by [WP Register](https://github.com/makeitworkpress/wp-register). |
| `'routes'` | An array with custom routes and their templates, executed by [WP Router](https://github.com/makeitworkpress/wp-router). |

The classes that execute each key can be changed with the `waterfall_execute_methods` filter.

## Registering Post Types, Taxonomies, Sidebars or Menus
This example registers a reviews post type and a reviews category taxonomy, a sidebar and a menu.

```php
$waterfall->config->add( 'register', [
    'post_types' => [
        [
            'name'      => 'reviews',
            'plural'    => __('Reviews', 'textdomain'),
            'singular'  => __('Review', 'textdomain'),
            'slug'      => 'reviews',
            'args'      => [
                'has_archive'   => true,
                'menu_icon'     => 'dashicons-star-filled',
                'show_in_rest'  => true,
                'supports'      => ['author', 'comments', 'editor', 'excerpt', 'thumbnail', 'title']
            ]
        ]
    ],
    'taxonomies' => [
        [
            'name'      => 'reviews_category',
            'object'    => 'reviews',
            'plural'    => __('Categories', 'textdomain'),
            'singular'  => __('Category', 'textdomain'),
            'args'      => ['hierarchical' => true]
        ]
    ],
    'sidebars' => [
        ['id' => 'reviews-widgets', 'name' => __('Reviews Widgets', 'textdomain'), 'description' => __('Widgets for reviews.', 'textdomain')]
    ],
    'menus' => [
        'reviews-menu' => __('Reviews Menu', 'textdomain')
    ]
] );
```

The `args` are passed to `register_post_type` and `register_taxonomy`. Waterfall itself registers its image sizes, menus and sidebars under the same keys, in `configurations/register.php`. For the details of this array, including widgets, image sizes and blocks, see the [WP Register repository](https://github.com/makeitworkpress/wp-register).

Post types can also be registered without code, in the Types tab of the [theme settings](https://github.com/makeitworkpress/waterfall/wiki/Basic-Settings).

## Adding Options, Meta Boxes and Customizer Settings
The `options` key contains an array of option groups. Each group has a `frame`, which is `options` for an options page, `meta` for a meta box or `customizer` for customizer settings, and `fields` with the configuration of that frame. Waterfall uses the following groups:

| Group | Frame | Description |
| ---- | ---- | ----------- |
| `'options'` | `options` | The Waterfall theme settings page, see `configurations/options.php`. |
| `'post_meta'` | `meta` | The Custom Fields meta box in posts and pages, see `configurations/postmeta.php`. |
| `'customizer_general'` | `customizer` | The General, Site Identity, Background and Social Media sections, see `configurations/customizer/general.php`. |
| `'colors_panel'` | `customizer` | The Colors panel, see `configurations/customizer/colors.php`. |
| `'layout_panel'` | `customizer` | The Layout panel, see `configurations/customizer/layout.php`. |
| `'typography_panel'` | `customizer` | The Typography panel, see `configurations/customizer/typography.php`. |
| `'woocommerce'` | `customizer` | The Woocommerce panel, if WooCommerce is active. |
| `'bbpress'` | `customizer` | The bbPress panel, if bbPress is active. |

To keep the front-end fast, Waterfall only loads these groups in the admin (the options page and meta box) and in the customizer. The custom fields are also only processed there.

### Adding a meta box
This example adds a meta box with a field to the reviews post type. Use a new group name, so it is added as a separate meta box.

```php
$waterfall->config->add( 'options', [
    'review_meta' => [
        'frame'     => 'meta',
        'fields'    => [
            'class'     => 'tabs-left',
            'context'   => 'normal',
            'id'        => 'review_meta',
            'priority'  => 'high',
            'screen'    => ['reviews'],
            'single'    => true,
            'title'     => __('Review Settings', 'textdomain'),
            'type'      => 'post',
            'sections'  => [
                [
                    'icon'      => 'build',
                    'id'        => 'general',
                    'title'     => __('General', 'textdomain'),
                    'fields'    => [
                        [
                            'columns'       => 'half',
                            'id'            => 'reviewed_item',
                            'title'         => __('Product Reviewed', 'textdomain'),
                            'description'   => __('Name of the product that is reviewed.', 'textdomain'),
                            'type'          => 'input'
                        ]
                    ]
                ]
            ]
        ]
    ]
] );
```

### Adding a tab to the theme settings
Because this example uses the `options` group of Waterfall, the section is added as a new tab to the existing theme settings page. Its values are saved in the `waterfall_options` option, and can be retrieved with `wf_get_data('options', 'rating_style')`.

```php
$waterfall->config->add( 'options', [
    'options' => [
        'frame'     => 'options',
        'fields'    => [
            'sections'  => [
                [
                    'icon'      => 'star',
                    'id'        => 'review_general',
                    'title'     => __('Review Settings', 'textdomain'),
                    'fields'    => [
                        [
                            'columns'   => 'fourth',
                            'id'        => 'rating_style',
                            'title'     => __('Rating Style', 'textdomain'),
                            'type'      => 'select',
                            'options'   => [
                                'stars' => __('Stars', 'textdomain'),
                                'bars'  => __('Bars', 'textdomain')
                            ]
                        ]
                    ]
                ]
            ]
        ]
    ]
] );
```

### Adding customizer settings
This example adds a section to the Layout panel. Its values are saved in the `waterfall_layout` theme mod, and can be retrieved with `wf_get_data('layout', 'reviews_rating_display')`.

```php
$waterfall->config->add( 'options', [
    'layout_panel' => [
        'frame'     => 'customizer',
        'fields'    => [
            'sections'  => [
                [
                    'id'        => 'reviews_rating',
                    'title'     => __('Review Ratings', 'textdomain'),
                    'fields'    => [
                        [
                            'default'   => '',
                            'id'        => 'reviews_rating_display',
                            'title'     => __('Display the rating in the title section', 'textdomain'),
                            'type'      => 'checkbox'
                        ]
                    ]
                ]
            ]
        ]
    ]
] );
```

For the details of these arrays and the available field types, see the [WP Custom Fields repository](https://github.com/makeitworkpress/wp-custom-fields).

## Enqueuing Scripts or Styles
This example adds a style and a script with localized data. By default, assets are enqueued on the front-end. Use the `context` key to enqueue them in the admin (`admin`), in both (`both`) or on the login page (`login`).

```php
$waterfall->config->add( 'enqueue', [
    [
        'handle'    => 'child-style',
        'src'       => get_stylesheet_directory_uri() . '/assets/css/child.css'
    ],
    [
        'handle'    => 'child-scripts',
        'src'       => get_stylesheet_directory_uri() . '/assets/js/child.js',
        'name'      => 'childData',
        'localize'  => [
            'ajaxUrl'   => admin_url('admin-ajax.php')
        ]
    ]
] );
```

For the details of this array, see the [WP Enqueue repository](https://github.com/makeitworkpress/wp-enqueue).

## Registering Elementor Widgets
This example registers two Elementor widgets by their class names. The classes should extend `\Elementor\Widget_Base` and should be loadable, for example through composer or the autoloader of Waterfall, which also loads classes from the `classes` folder of a child theme. The widgets are only registered if Elementor is active, and are shown in the Waterfall category of the Elementor editor if they return `waterfall-widgets` in their `get_categories` method.

```php
$waterfall->config->add( 'elementor', [
    'Waterfall_Reviews\Views\Elementor\Filter',
    'Waterfall_Reviews\Views\Elementor\Reviews'
] );
```

Waterfall registers its own Breadcrumbs and Terms widgets in the same way.

## Registering Template Routes
This example adds the `/custom/` permalink, which displays the `templates/custom.php` template from the child theme or from Waterfall. The key of the route is the name of the template, and the title is used as the document title.

```php
$waterfall->config->add( 'routes', [
    'custom' => ['route' => 'custom', 'title' => __('Custom Template Title', 'textdomain')]
] );
```

Save your permalinks under Settings, Permalinks after adding a route. For the details of this array, see the [WP Router repository](https://github.com/makeitworkpress/wp-router).

## Removing Configurations
The `delete` method removes configurations. Without a second argument, the complete key is removed. Otherwise, the given named keys are removed, and values in lists are removed by their value.

```php
// Removes the Terms widget of Waterfall
$waterfall->config->delete( 'elementor', ['Views\Elementor_Widgets\Terms'] );

// Removes the Woocommerce customizer settings of Waterfall
$waterfall->config->delete( 'options', ['woocommerce' => true] );
```

## Filtering all Configurations
The `waterfall_configurations` filter receives the configuration object just before the configurations are executed, on `after_setup_theme` with priority 10. Its configurations are found in the `configurations` property.

```php
add_filter('waterfall_configurations', function($config) {

    // Removes the top menu of Waterfall
    unset( $config->configurations['register']['menus']['top-menu'] );

    return $config;

});
```
