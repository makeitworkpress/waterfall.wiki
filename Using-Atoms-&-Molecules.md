Waterfall builds its templates with [WP Components](https://github.com/makeitworkpress/wp-components), a library of components that is included in the theme. The components are of two types:
* An **atom** is a single component, such as a title, a button, an image, sharing buttons, breadcrumbs or a list of terms.
* A **molecule** consists of multiple atoms, such as the site header, a grid of posts, a slider or a section.

Many filter hooks of Waterfall pass the arguments of these components, so you can add, change or remove atoms. For the components and their properties, see the [WP Components repository](https://github.com/makeitworkpress/wp-components).

## Rendering components
Components are rendered with the `Build` class of WP Components, or with the shorter helper functions `wpc_atom()` and `wpc_molecule()`. Both accept the name of the component, an array of properties and whether to render (`true`, the default) or return the component.

```php
// Renders a button atom
wpc_atom('button', ['label' => __('Contact us', 'textdomain'), 'attributes' => ['href' => '/contact/']]);

// Returns the breadcrumbs atom as a string
$breadcrumbs = MakeitWorkPress\WP_Components\Build::atom('breadcrumbs', [], false);
```

## Adding a Molecule
This example adds a slider molecule at the beginning of the main content of every page, with two images by their attachment ids. It uses the `waterfall_main_content_begin` action hook, which is executed just after the opening `<main>` tag. The slider uses [Tiny Slider](https://github.com/ganlanyuan/tiny-slider), and its `options` are passed to Tiny Slider.

```php
add_action('waterfall_main_content_begin', function() {

    wpc_molecule('slider', [
        'attributes'    => [
            'class' => 'case-image-slider'
        ],
        'options'       => [
            'autoHeight'    => true,
            'controls'      => false,
            'mode'          => 'carousel',
            'nav'           => true
        ],
        'slides'        => [
            ['image' => ['image' => 14, 'size' => 'hd']],
            ['image' => ['image' => 17, 'size' => 'hd']]
        ]
    ]);

});
```

The `image` of a slide accepts the properties of the image atom. Slides can also contain `atoms` and a `video`.

## Adding Atoms to a Molecule
This example adds a description at the end of the title section of single posts and pages. It uses the `waterfall_content_header_args` filter, which passes the arguments for the title section. The atoms in this section are keyed by name, such as `title`, `description` and `image`, so you can also change or remove existing atoms.

```php
add_filter('waterfall_content_header_args', function($args) {

    $args['atoms']['details'] = [
        'atom'          => 'description',
        'properties'    => ['description' => __('Description', 'textdomain')]
    ];

    return $args;

});
```

The same approach works for the other `_args` filters, such as `waterfall_archive_header_args` for the title section of archives. In the posts molecule, used by `waterfall_archive_posts_args` and `waterfall_related_args`, the atoms of each post are found under `post_properties`, in `header_atoms`, `content_atoms` and `footer_atoms`.

## Blocks
WP Components also registers its atoms and molecules as blocks, named `wpc/{component}`, such as `wpc/button` or `wpc/slider`. In the block editor, you find them in the Components: Atoms and Components: Molecules categories. The blocks are rendered with the same templates as the PHP functions.

The configuration of WP Components can be changed with the `wf_wp_components_config` filter. For example, this disables the blocks:

```php
add_filter('wf_wp_components_config', function($config) {
    $config['blocks'] = false;
    return $config;
});
```

The available configuration keys are listed in the [WP Components repository](https://github.com/makeitworkpress/wp-components). Use this filter in a plugin or in the functions.php of a child theme, because WP Components is loaded when the theme boots.

## Filter and Action Hooks
For all filter and action hooks of Waterfall, see the [Filter and Action Hooks](https://github.com/makeitworkpress/waterfall/wiki/Filter-and-Action-Hooks) page.
