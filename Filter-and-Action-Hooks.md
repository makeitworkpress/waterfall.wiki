Waterfall has action and filter hooks to change its templates, settings and configurations. This page lists all hooks of the theme. The action hooks and the filters for template data are used by the PHP templates of the classic theme, not by the [block theme](https://github.com/makeitworkpress/waterfall/wiki/Block-Theme). The components of WP Components and the other Make it WorkPress packages have hooks of their own, which are documented in their repositories.

## Action Hooks
Action hooks allow you to add content at specific places in the templates. None of the action hooks of Waterfall pass parameters.

```php
// Displays a notice above the content of single posts
add_action('waterfall_before_post_content', function() {
    echo '<p class="post-notice">' . esc_html__('This article is updated regularly.', 'textdomain') . '</p>';
});
```

### Header and footer
These hooks are executed on every page that uses the header and footer of the theme (`templates/header.php` and `templates/footer.php`).

| Name | Description |
| ---- | ----------- |
| `waterfall_before_header` | Executed before the site header. |
| `waterfall_after_header` | Executed after the site header. |
| `waterfall_main_content_begin` | Executed just after the opening `<main>` tag. |
| `waterfall_main_content_end` | Executed just before the closing `</main>` tag. |
| `waterfall_before_footer` | Executed before the site footer. |
| `waterfall_after_footer` | Executed after the site footer. |

### Singular template
These hooks are executed in `templates/singular.php`, used for single posts, pages and other post types. The `{post_type}` in the name is the name of the post type, so for posts the first hook is `waterfall_before_post_header`, and for pages `waterfall_before_page_header`.

These hooks are not executed if the page is designed with the theme builder of Elementor Pro.

| Name | Description |
| ---- | ----------- |
| `waterfall_before_{post_type}_header` | Executed before the title section. |
| `waterfall_after_{post_type}_header` | Executed after the title section. |
| `waterfall_before_{post_type}_content_container` | Executed before the container with the content and sidebar. |
| `waterfall_before_{post_type}_content` | Executed before the content. |
| `waterfall_after_{post_type}_content` | Executed after the content. |
| `waterfall_after_{post_type}_sidebar` | Executed after the sidebar. |
| `waterfall_after_{post_type}_content_container` | Executed after the container with the content and sidebar. |
| `waterfall_after_{post_type}_main_content` | Executed after the main content section. |
| `waterfall_before_{post_type}_related` | Executed before the related posts and post navigation. |
| `waterfall_after_{post_type}_related` | Executed after the related posts and post navigation. |
| `waterfall_before_{post_type}_footer` | Executed before the content footer, which contains elements such as the author and comments. |
| `waterfall_after_{post_type}_footer` | Executed after the content footer. |

If a function is hooked to the `related` or `footer` hooks of a post type, that section is displayed even if it has no related posts, navigation, author, comments or sharing buttons enabled.

### Archive template
These hooks are executed in `templates/index.php`, used for archives and the blog page. They are not executed if the archive is designed with the theme builder of Elementor Pro.

| Name | Description |
| ---- | ----------- |
| `waterfall_before_archive_header` | Executed before the archive title section. |
| `waterfall_after_archive_header` | Executed after the archive title section. |
| `waterfall_before_archive_content_container` | Executed before the container with the posts and sidebar. |
| `waterfall_before_archive_posts` | Executed before the posts. |
| `waterfall_after_archive_posts` | Executed after the posts. |
| `waterfall_after_archive_sidebar` | Executed after the sidebar. |
| `waterfall_after_archive_content_container` | Executed after the container with the posts and sidebar. |
| `waterfall_after_archive_main_content` | Executed after the main content section. |

### Search template
These hooks are executed in `templates/search.php`, used for search results. They are not executed if the search page is designed with the theme builder of Elementor Pro.

| Name | Description |
| ---- | ----------- |
| `waterfall_before_search_header` | Executed before the search title section. |
| `waterfall_after_search_header` | Executed after the search title section. |
| `waterfall_before_search_content_container` | Executed before the container with the results and sidebar. |
| `waterfall_before_search_posts` | Executed before the search results. |
| `waterfall_after_search_posts` | Executed after the search results. |
| `waterfall_after_search_sidebar` | Executed after the sidebar. |
| `waterfall_after_search_content_container` | Executed after the container with the results and sidebar. |
| `waterfall_after_search_main_content` | Executed after the main content section. |

### 404 template
These hooks are executed in `templates/404.php`. They are not executed if the 404 page is designed with the theme builder of Elementor Pro.

| Name | Description |
| ---- | ----------- |
| `waterfall_before_404_header` | Executed before the 404 title section. |
| `waterfall_after_404_header` | Executed after the 404 title section. |

### WooCommerce templates
These hooks are executed in `templates/woocommerce/archive-product.php` (the shop and product archives) and `templates/woocommerce/single-product.php` (single products). They are not executed if these pages are designed with the theme builder of Elementor Pro.

| Name | Description |
| ---- | ----------- |
| `waterfall_before_product_archive_header` | Executed before the product archive title section. |
| `waterfall_after_product_archive_header` | Executed after the product archive title section. |
| `waterfall_before_product_archive_content_container` | Executed before the container with the products and sidebar. |
| `waterfall_before_product_archive_posts` | Executed before the products. |
| `waterfall_after_product_archive_posts` | Executed after the products. |
| `waterfall_after_product_archive_sidebar` | Executed after the sidebar. |
| `waterfall_after_product_archive_content_container` | Executed after the container with the products and sidebar. |
| `waterfall_before_product_breadcrumbs` | Executed before the breadcrumbs of a single product. |
| `waterfall_before_product_content_container` | Executed before the container with the product and sidebar. |
| `waterfall_before_product_content` | Executed before the product content. |
| `waterfall_after_product_content` | Executed after the product content. |
| `waterfall_after_product_sidebar` | Executed after the sidebar. |
| `waterfall_after_product_content_container` | Executed after the container with the product and sidebar. |

The product archive template also executes the hooks of WooCommerce itself: `woocommerce_archive_description`, `woocommerce_before_shop_loop`, `woocommerce_shop_loop`, `woocommerce_after_shop_loop` and `woocommerce_no_products_found`, and the `woocommerce_show_page_title` filter.

### bbPress template
These hooks are executed in `templates/bbpress/bbpress-template.php`, used for the pages of bbPress. They are not executed if the page is designed with the theme builder of Elementor Pro.

| Name | Description |
| ---- | ----------- |
| `waterfall_before_bbpress_header` | Executed before the title section. |
| `waterfall_after_bbpress_header` | Executed after the title section. |
| `waterfall_before_bbpress_content_container` | Executed before the container with the content and sidebar. |
| `waterfall_before_bbpress_content` | Executed before the content. Not executed if the content is private. |
| `waterfall_after_bbpress_content` | Executed after the content. Not executed if the content is private. |
| `waterfall_after_bbpress_content_container` | Executed after the container with the content and sidebar. |
| `waterfall_after_bbpress_main_content` | Executed after the main content section. |
| `waterfall_bbpress_private` | Executed before the notification that is shown instead of the content, if the content is hidden for visitors who are not logged in. This is set per bbPress type in the customizer. |

### The Events Calendar template
These hooks are executed in `templates/events-calendar/events-template.php`, used for the views of The Events Calendar.

| Name | Description |
| ---- | ----------- |
| `waterfall_before_tribe_events_content_container` | Executed before the content container. |
| `waterfall_before_tribe_events_content` | Executed before the events content. |
| `waterfall_after_tribe_events_content` | Executed after the events content. |
| `waterfall_after_tribe_events_content_container` | Executed after the content container. |

### Elementor template
The Elementor Full Width (header-footer) page template is replaced by `templates/elementor/header-footer.php`, so the header and footer of Waterfall are used. This template executes the hooks of Elementor: `elementor/page_templates/header-footer/before_content` and `elementor/page_templates/header-footer/after_content`.

&nbsp;
## Filter Hooks
Filter hooks allow you to change data. A filter function should always return the (changed) first parameter.

### General
| Name | Parameters | Description |
| ---- | ---------- | ----------- |
| `waterfall_configurations` | `$config` The configuration object (`MakeitWorkPress\WP_Config\Config`) | Filters all configurations of the theme just before they are executed, on `after_setup_theme` with priority 10. The configurations are found in `$config->configurations`. See [Extending Configurations](https://github.com/makeitworkpress/waterfall/wiki/Extending-Configurations). |
| `waterfall_execute_methods` | `$methods` An array with configuration keys and class names | The classes that execute each configuration key: `enqueue`, `register`, `routes` and `options`. |
| `wf_wp_components_config` | `$config` An array with configurations | The configurations for booting WP Components, such as `blocks`, `css`, `js` and `maps`. Contains the Google Maps API key from the theme settings by default. |
| `waterfall_language_path` | `$path` The path to the language files | The folder from which the translations are loaded. Defaults to the `languages` folder of the child theme if it exists, otherwise that of Waterfall. |
| `waterfall_exlude_post_types` | `$post_types` An array of post type names | The public post types that are excluded from the post types Waterfall saves for its settings, such as the customizer post types and the post meta. Note the spelling of `exlude`. |
| `waterfall_templates` | `$templates` An array of template types | The template types, such as `single` and `archive`, for which WordPress looks for templates in the `templates` folder of the theme. |
| `waterfall_sidebar_class` | `$class` The class name | The body class that determines the sidebar position, such as `waterfall-right-sidebar`. |
| `waterfall_block_theme` | `$enabled` Whether the Block Theme setting is enabled | Enables or disables the block theme, regardless of the setting. Add this filter in a plugin or in the `functions.php` of a child theme. See [Block Theme](https://github.com/makeitworkpress/waterfall/wiki/Block-Theme). |

### Structured data
| Name | Parameters | Description |
| ---- | ---------- | ----------- |
| `waterfall_blog_schema_post_types` | `$types` An array of post type names | The post types that use the Blog and BlogPosting structured data. Defaults to `['post']`. |
| `waterfall_blog_scheme_post_types` | `$types` An array of post type names | **Deprecated since 4.0.0.** Use `waterfall_blog_schema_post_types` instead. Still applied after the new filter, but gives a deprecation notice. |
| `waterfall_main_schema` | `$schema` The schema url | Formerly the type of the `<main>` element, such as `http://schema.org/WebPageElement` or `https://schema.org/SearchResultsPage`. If the url ends with a type of webpage, such as `AboutPage` or `ItemPage`, this is the type of the webpage in the structured data. |
| `waterfall_singular_schema` | `$schema` The former microdata attributes | Formerly the microdata attributes of the article in single posts and pages, such as `itemscope="itemscope" itemtype="http://schema.org/CreativeWork"`. The type in `itemtype` is the type of the main post in the structured data, such as `Article`. |

Structured data is added as JSON-LD, see the README of Waterfall. To add or change data, use the `Schema` class and the `components_schema_*` filters of [WP Components](https://github.com/makeitworkpress/wp-components#structured-data).

```php
// Uses the blog structured data for the news post type as well
add_filter('waterfall_blog_schema_post_types', function($types) {
    $types[] = 'news';
    return $types;
});
```

### Template data
Each template has a view class in `classes/views`, which loads the settings it needs and prepares the arguments for the components. The properties filters contain the keys of the settings that are loaded, grouped by their type (such as `options`, `customizer`, `layout` or `meta`). The other filters contain the arguments for the components from [WP Components](https://github.com/makeitworkpress/wp-components), as explained in [Using Atoms & Molecules](https://github.com/makeitworkpress/waterfall/wiki/Using-Atoms-&-Molecules).

| Name | Parameters | Description |
| ---- | ---------- | ----------- |
| `waterfall_meta_properties` | `$properties` The post meta values, `$class` The name of the view class | The post meta values loaded for a single post or page. |
| `waterfall_customizer_properties` | `$properties` The customizer values, `$class` The name of the view class | The general customizer values loaded for a template. |
| `waterfall_layout_properties` | `$properties` The layout values, `$class` The name of the view class | The layout customizer values loaded for a template. |
| `waterfall_woocommerce_properties` | `$properties` The WooCommerce values, `$class` The name of the view class | The Woocommerce customizer values loaded for a template. |
| `waterfall_bbpress_properties` | `$properties` The bbPress values, `$class` The name of the view class | The bbPress customizer values loaded for a template. |
| `waterfall_disabled_section` | `$disabled` Whether the section is disabled, `$prefix` The section, `$context` The context of the post meta | Whether a section of a template is disabled, by the customizer or the post meta. The `$prefix` is the section, prefixed by the type of the template if it has one, such as `post_related` or `header`. |

### Site header and footer
| Name | Parameters | Description |
| ---- | ---------- | ----------- |
| `waterfall_header_properties` | `$properties` The setting keys | The settings that are loaded for the site header. |
| `waterfall_header_args` | `$args` The header arguments | The arguments for the header molecule. |
| `waterfall_footer_properties` | `$properties` The setting keys | The settings that are loaded for the site footer. |
| `waterfall_footer_args` | `$args` The footer arguments | The arguments for the footer molecule. |
| `waterfall_footer_scroll_args` | `$args` The scroll button arguments | The arguments for the scroll atom of the scroll to top button. |

### Singular template
| Name | Parameters | Description |
| ---- | ---------- | ----------- |
| `waterfall_singular_properties` | `$properties` The setting keys | The settings that are loaded for single posts and pages. |
| `waterfall_social_share_networks` | `$networks` An array of network names | The social networks for which sharing buttons can be enabled in the customizer. Defaults to `facebook`, `twitter`, `linkedin`, `pinterest`, `reddit`, `pocket` and `whatsapp`. |
| `waterfall_content_header_args` | `$args` The title section arguments | The arguments for the title section of single posts and pages, rendered as section molecule. Also used for the title section of single forums, topics, replies and user profiles of bbPress. |
| `waterfall_content_content_args` | `$args` The content arguments | The arguments for the content atom. |
| `waterfall_content_sidebar_args` | `$args` The sidebar arguments | The arguments for the sidebar atom. |
| `waterfall_related_args` | `$args` The related posts arguments | The arguments for the posts molecule that displays the related posts, including the `query_args` for the related posts. |
| `waterfall_related_paginate_args` | `$args` The pagination arguments | The arguments for the pagination atom that links to the next and previous post. |
| `waterfall_content_footer_args` | `$args` The content footer arguments | The arguments for the content footer, with the sharing buttons, author and comments, rendered as section molecule. |

```php
// Removes the Pocket sharing button
add_filter('waterfall_social_share_networks', function($networks) {
    return array_diff($networks, ['pocket']);
});
```

### Archive and search templates
| Name | Parameters | Description |
| ---- | ---------- | ----------- |
| `waterfall_index_properties` | `$properties` The setting keys | The settings that are loaded for archives and search pages. |
| `waterfall_archive_header_args` | `$args` The title section arguments | The arguments for the title section of archives and search pages. Also used for the forums page of bbPress. |
| `waterfall_archive_filter_args` | `$args` The filter arguments | The arguments for the terms atom that displays the taxonomy filter above the posts, if enabled in the customizer. |
| `waterfall_archive_posts_args` | `$args` The posts arguments | The arguments for the posts molecule that displays the posts in archives and search pages. |
| `waterfall_archive_sidebar_args` | `$args` The sidebar arguments | The arguments for the sidebar atom in archives and search pages. |

### 404 template
| Name | Parameters | Description |
| ---- | ---------- | ----------- |
| `waterfall_404_properties` | `$properties` The setting keys | The settings that are loaded for the 404 page. |
| `waterfall_404_header_args` | `$args` The title section arguments | The arguments for the title section of the 404 page. |

### WooCommerce templates
| Name | Parameters | Description |
| ---- | ---------- | ----------- |
| `waterfall_catalog_properties` | `$properties` The setting keys | The settings that are loaded for the shop and product archives. |
| `waterfall_product_archive_header_args` | `$args` The title section arguments | The arguments for the title section of the shop and product archives. |
| `waterfall_product_properties` | `$properties` The setting keys | The settings that are loaded for single products. |
| `waterfall_single_product_breadcrumbs` | `$args` The breadcrumbs arguments | The arguments for the breadcrumbs atom of single products, with the `taxonomy` that is displayed in the breadcrumbs and `archive`. |

### bbPress
| Name | Parameters | Description |
| ---- | ---------- | ----------- |
| `waterfall_bbpress_types` | `$types` An array of bbPress types and their labels | The bbPress types that get customizer settings and sidebars: the forums page, forums, topics and replies. |
| `bbpress_private_notification` | `$notification` The notification html | The notification shown instead of the content of bbPress pages that are hidden for visitors who are not logged in. |

### Customizer options
These filters contain the choices for customizer settings. Each filter passes an array with the values as keys and the labels as values.

| Name | Description |
| ---- | ----------- |
| `waterfall_image_sizes` | The image sizes that can be selected, such as for featured images. |
| `waterfall_column_options` | The number of columns of grids. |
| `waterfall_grid_gaps` | The gaps between the columns of grids. |
| `waterfall_sidebar_options` | The positions of sidebars. |
| `waterfall_container_options` | The width options for sections, such as default or fullwidth. |
| `waterfall_height_options` | The minimum heights of sections, such as the title section. |
| `waterfall_align_options` | The text alignment options. |
| `waterfall_button_options` | The options for the scroll button in the title section. |
| `waterfall_background_options` | The display options for the featured image in the title section. |
| `waterfall_float_options` | The float options for elements such as images. |
| `waterfall_grid_options` | The display styles for posts, a grid or a list. |

### Other utilities
| Name | Parameters | Description |
| ---- | ---------- | ----------- |
| `waterfall_social_loaded_networks` | `$networks` An array of network keys and labels | The social networks of which the urls from the Social Media section of the customizer are loaded, for example for the social icons in the header and footer. |
| `waterfall_archive_post_type` | `$type` The post type | The main post type of the current archive, which determines the customizer settings that are used. |
