Waterfall has many filters and action hooks which allow you to modify settings and templates.

## Action Hooks

| Name | Passed parameters | Description | 
| ---- | ----------------- | ----------- | 
| ``'waterfall_meta_properties'`` | ``$properties`` The meta properties | The post meta properties load in a template |
| ``'waterfall_customizer_properties'`` | ``$field`` The customizer | The customizer properties load in a template |

&nbsp;
## Filter Hooks

### Basic Template Classes
| Name | Passed parameters | Description | 
| ---- | ----------------- | ----------- | 
| ``'waterfall_meta_properties'`` | ``$properties`` The meta properties, ``$class`` The view class which fills these properties.  | The post meta properties load in a template |
| ``'waterfall_customizer_properties'`` | ``$properties`` The general customizer properties, ``$class`` The view class which fills these properties.  | The general customizer properties load in a template |
| ``'waterfall_layout_properties'`` | ``$properties`` The layout customizer properties being load for the given template, ``$class`` The view class which fills these properties.  | The layout customizer properties load in a template |
| ``'waterfall_woocommerce_properties'`` | ``$properties`` The woocommerce customizer properties, ``$class`` The view class which fills these properties.  | The woocommerce customizer properties load in a template |
| ``'waterfall_disabled_section'`` | ``$disabled`` Boolean value if a section is disabled, ``$prefix`` The current section being disabled, ``$context`` A more specific context of the section for singular posts or pages which is disabled.  | If a certain section in a template is disabled |

### The footer template class
| Name | Passed parameters | Description | 
| ---- | ----------------- | ----------- | 
| ``'waterfall_footer_properties'`` | ``$properties`` The custom footer data properties | The keys for the properties that are loaded for the site footer |
| ``'waterfall_footer_args'`` | ``$args`` The footer molecule arguments | The arguments for the footer molecule, a component from [WP Components](https://github.com/makeitworkpress/wp-components) |

### The header template class
| Name | Passed parameters | Description | 
| ---- | ----------------- | ----------- | 
| ``'waterfall_header_properties'`` | ``$properties`` The custom header data properties | The keys for the properties that are loaded for the site header|
| ``'waterfall_header_args'`` | ``$args`` The header molecule arguments | The arguments for the header molecule, a component from [WP Components](https://github.com/makeitworkpress/wp-components) |

### The index template class
| Name | Passed parameters | Description | 
| ---- | ----------------- | ----------- | 
| ``'waterfall_index_properties'`` | ``$properties`` The custom index properties | The keys for the properties that are loaded for the content of archives |
| ``'waterfall_archive_header_args'`` | ``$args`` The archive title header molecule arguments | The arguments for the archive post-header molecule, a component from [WP Components](https://github.com/makeitworkpress/wp-components) |
| ``'waterfall_archive_posts_args'`` | ``$args`` The archive posts molecule arguments | The arguments for the archive posts molecule, which is responsible for displaying the posts in an archive. This is a component from [WP Components](https://github.com/makeitworkpress/wp-components) 

### The nothing template class
| Name | Passed parameters | Description | 
| ---- | ----------------- | ----------- | 
| ``'waterfall_404_properties'`` | ``$properties`` The custom 404 page properties | The keys for the properties that are loaded for the 404 page |
| ``'waterfall_404_header_args'`` | ``$args`` The 404 page title header molecule arguments | The arguments for the 404 post-header molecule, a component from [WP Components](https://github.com/makeitworkpress/wp-components) |

### The product template class
| Name | Passed parameters | Description | 
| ---- | ----------------- | ----------- | 
| ``'waterfall_product_properties'`` | ``$properties`` The single product page properties | The keys for the properties that are loaded for the single product page |
| ``'waterfall_single_product_breadcrumbs'`` | ``$args`` The breadcrumb arguments | The arguments for the breadcrumbs on a single procuct page. The breadcrumb is a component from [WP Components](https://github.com/makeitworkpress/wp-components) |

### The shop template class
| Name | Passed parameters | Description | 
| ---- | ----------------- | ----------- | 
| ``'waterfall_catalog_properties'`` | ``$properties`` The catalog page properties | The keys for the properties that are loaded for the woocommerce catalog page |
| ``'woocommerce_show_page_title'`` | ``$show`` Boolean value if the catalog title is shown | The filter for displaying the title in the catalog or shop page |
| ``'waterfall_product_archive_header_args'`` | ``$args`` The catalog page title header molecule arguments | The arguments for the catalog page post-header molecule, a component from [WP Components](https://github.com/makeitworkpress/wp-components) |

### The singular template class
| Name | Passed parameters | Description | 
| ---- | ----------------- | ----------- | 
| ``'waterfall_social_share_networks'`` | ``$networks`` An array of social sharing networks | The keys for the social sharing networks that may be shown in the sharing buttons |
| ``'waterfall_singular_properties'`` | ``$properties`` The singular template properties | The keys for the properties that are loaded in a singular template |
| ``'waterfall_singular_scheme'`` | ``$scheme`` The string for the micro scheme | The micro scheme that is used for pages or posts, such as ``'itemscope="itemscope" itemtype="http://schema.org/CreativeWork"'``  |
| ``'waterfall_content_header_args'`` | ``$args`` The singular template title header molecule arguments | The arguments for the singular template post-header molecule, a component from [WP Components](https://github.com/makeitworkpress/wp-components) |
| ``'waterfall_content_content_args'`` | ``$args`` The array of singular template content arguments | The arguments for the content displayed in singular templates. This content is a component from [WP Components](https://github.com/makeitworkpress/wp-components) |
| ``'waterfall_content_sidebar_args'`` | ``$args`` The array of singular template sidebar arguments | The arguments for the sidebar displayed in singular templates. This sidebar is a component from [WP Components](https://github.com/makeitworkpress/wp-components) |
| ``'waterfall_related_args'`` | ``$args`` The array of singular template related posts arguments | The arguments for the related posts displayed in singular templates. The related posts are a component from [WP Components](https://github.com/makeitworkpress/wp-components) |