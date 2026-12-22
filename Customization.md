The customizer is the WordPress screen in which you change the appearance of your website, with a live preview of your changes. Waterfall adds most of its settings to the customizer, so the layout, colors and typography can be changed in detail.

You find the customizer under Appearance, Customize, at `/wp-admin/customize.php`.

With the [block theme](https://github.com/makeitworkpress/waterfall/wiki/Block-Theme) enabled, these settings are hidden and no longer applied, as the layout is then edited in the site editor. Their values are kept for when the block theme is disabled.

## Customizer Settings
Waterfall adds the following panels and sections to the customizer:
* **General:** the excerpt length in archives and the lightbox for linked images. If The Events Calendar is active, you can also select a custom page for the events overview.
* **Site Identity:** besides the default logo, a transparent logo (used with a transparent header), a mobile logo, a transparent mobile logo, a footer logo and a custom link for the footer logo.
* **Background:** the background color and image of the website.
* **Social Media:** your email address, telephone number and social media channels, such as Facebook, Instagram, LinkedIn, YouTube and WhatsApp. These are displayed in the header or footer, if enabled in the layout settings.
* **Colors:** the colors for general elements, the header, the content, the footer and buttons and forms. With WooCommerce active, there are colors for WooCommerce as well.
* **Layout:** the layout settings for the following parts of the website:
  * **Global:** a default or boxed layout, the maximum width of the content and of the boxed layout and the border radius of buttons. With Elementor active, also the alignment of Elementor containers with the theme and the top and bottom padding of Elementor sections and containers.
  * **Header:** the width, height and behaviour of the header (fixed, transparent, hidden or shrinking when scrolling), the position of the logo and menu, the mobile menu, the search icon, social icons and a top header with a menu and description.
  * **Each post type:** the title section (featured image, breadcrumbs, height, width and alignment), the main content and its sidebar, sharing buttons, related posts and post navigation, and the content footer with the author and comments.
  * **Archives of each post type** (except pages): the archive title section, the sidebar, a taxonomy filter and the style of the posts, such as a grid or list, the number of columns and the featured image.
  * **Search Page** and **404 Page:** the title section and the results or contents of these pages.
  * **Footer:** the width, the footer sidebars, the socket with the copyright message, the footer menu, social icons and the footer logo, and a scroll to top button.
* **Typography:** the fonts for general text, headings, specific headings and the footer.
* **Woocommerce** (with WooCommerce active): a shopping cart in the menu and settings for the product catalog, the product images (zoom, slider and lightbox) and single products.
* **bbPress** (with bbPress active): layout settings for the forums page, forums, topics, replies and user profiles, and whether these are hidden for visitors who are not logged in.

The post types with layout settings are selected under Customizer Post Types in the [theme settings](https://github.com/makeitworkpress/waterfall/wiki/Basic-Settings). By default, these are posts and pages, and reviews and events if the Waterfall Reviews or Waterfall Events plugin is active.

## Elementor Theme Builder
If parts of the website are designed with the theme builder of Elementor Pro, such as the header, footer, single posts or archives, the customizer does not show the layout settings for these parts. Instead, it indicates that they are designed by Elementor.

## Retrieving customizer settings
The customizer settings are saved in theme mods per panel: `waterfall_customizer` (the General, identity and social media settings), `waterfall_colors`, `waterfall_layout` and `waterfall_typography`, and `woocommerce` and `bbpress` for these plugins. You can retrieve them with `wf_get_data()`:

```php
// The lightbox setting from the General section
$lightbox = wf_get_data('customizer', 'lightbox');

// The sidebar position of single posts
$sidebar = wf_get_data('layout', 'post_sidebar_position');
```

## Adding new customizer fields
As a developer, you can add your own customizer panels, sections and fields. See [Extending Configurations](https://github.com/makeitworkpress/waterfall/wiki/Extending-Configurations) for more information.
