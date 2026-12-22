Welcome to the Waterfall Wiki. Here you can find information on installing, configuring and extending the Waterfall WordPress theme.

Waterfall 4.0.0 requires WordPress 6.9 or higher and PHP 8.1 or higher.

## Installation
Download the ZIP file of the latest [release](https://github.com/makeitworkpress/waterfall/releases) and rename the folder inside it to `waterfall`. Upload this folder to the themes folder of your WordPress installation (`wp-content/themes`), or zip it again and upload it under Appearance, Themes, Add New Theme, Upload Theme. Then activate the theme.

The compiled assets and the composer dependencies are included, so no build step is needed. Once the theme is active, new releases on GitHub are offered as updates in the WordPress dashboard.

## Supported plugins
Waterfall has specific support for the following plugins:
* **WooCommerce:** templates for the shop and single products, a Woocommerce customizer panel, product sidebars and product gallery settings.
* **Elementor:** support for the theme locations of Elementor Pro, Waterfall layout settings in the Elementor page settings, container alignment settings and the Breadcrumbs and Terms widgets.
* **bbPress:** a forum template, a bbPress customizer panel and sidebars for forums, topics and replies.
* **The Events Calendar:** a template for events and a setting for a custom events page.
* **ElasticPress:** optionally finds related posts with ElasticPress.
* **Polylang:** the language taxonomies are ignored when determining related posts and archives.
* **Waterfall Events and Waterfall Reviews:** plugins that extend the theme with events and reviews.

## Block Theme
Waterfall is a classic PHP theme by default, and can also be used as a block theme. With the Block Theme setting enabled, the whole site is edited in the site editor, with block templates that follow the default layout of the theme. Find more information on the [Block Theme](https://github.com/makeitworkpress/waterfall/wiki/Block-Theme) page.

## Basic Settings
The theme settings page contains settings for analytics, structured data, optimizations, synchronizing settings over a multisite network and custom post types and taxonomies. Find more information on the [Basic Settings](https://github.com/makeitworkpress/waterfall/wiki/Basic-Settings) page.

## Customization
The customizer contains settings for the layout, colors and typography of the website. Post types that are enabled in the theme settings get their own layout settings. Find more information on the [Customization](https://github.com/makeitworkpress/waterfall/wiki/Customization) page.

## Creating Content
Waterfall adds layout and title section settings to posts, pages and other post types. Find more information on the [Creating Content](https://github.com/makeitworkpress/waterfall/wiki/Creating-Content) page.

## Extending Waterfall
Waterfall loads its options page, customizer settings, post meta, post types, sidebars, scripts and styles from configurations, found in the `configurations` folder of the theme. Child themes and plugins can add to or change these configurations, for example to add custom fields, options, customizer settings, post types or Elementor widgets. Find more information on the [Extending Configurations](https://github.com/makeitworkpress/waterfall/wiki/Extending-Configurations) page.

The templates contain action and filter hooks, which are listed on the [Filter and Action Hooks](https://github.com/makeitworkpress/waterfall/wiki/Filter-and-Action-Hooks) page. The templates are built with atoms and molecules from WP Components, as explained on the [Using Atoms & Molecules](https://github.com/makeitworkpress/waterfall/wiki/Using-Atoms-&-Molecules) page.

There is a [basic child theme](https://github.com/makeitworkpress/waterfall-child) available for Waterfall, which you can use to customize the theme and add configurations.

### Dependencies
Waterfall uses the following packages from Make it WorkPress, included with composer:
* [WP Components](https://github.com/makeitworkpress/wp-components): the atoms and molecules used in the templates, also available as blocks.
* [WP Config](https://github.com/makeitworkpress/wp-config): stores the configurations of the theme.
* [WP Custom Fields](https://github.com/makeitworkpress/wp-custom-fields): the options page, the customizer settings and the meta boxes.
* [WP Enqueue](https://github.com/makeitworkpress/wp-enqueue): enqueues scripts and styles.
* [WP Optimize](https://github.com/makeitworkpress/wp-optimize): the optimizations in the theme settings.
* [WP Register](https://github.com/makeitworkpress/wp-register): registers post types, taxonomies, sidebars, menus and image sizes.
* [WP Router](https://github.com/makeitworkpress/wp-router): custom routes to templates.
* [WP Updater](https://github.com/makeitworkpress/wp-updater): updates the theme from GitHub.

For details on these dependencies, visit their repositories.

### Folder Structure
Unlike most themes, Waterfall places its template files in the `templates` folder. The theme has the following folders:
* `assets`: the styles (LESS and the compiled CSS) and the scripts.
* `classes`: the PHP classes, such as the class that boots the theme and the classes for supported plugins (`classes/plugins`).
* `classes/views`: the classes that prepare the data displayed in templates, and the Elementor widgets.
* `configurations`: the arrays with the options, post meta, customizer settings, registrations and scripts.
* `functions`: utility functions used by the theme, such as `wf_get_data()`.
* `block-theme`: the `theme.json` and index template of the block theme, see [Block Theme](https://github.com/makeitworkpress/waterfall/wiki/Block-Theme).
* `languages`: the translation files.
* `parts`: the template parts of the block theme, the header and footer.
* `templates`: the template files, such as `index.php`, `singular.php` and `search.php`, and the templates for supported plugins. It also contains the templates of the block theme, such as `single.html`.
* `vendor`: the composer dependencies.

A child theme can override a template by placing a file with the same name in its own `templates` folder.

### Building the assets
The styles and scripts are bundled with esbuild, which also compiles the LESS files. This requires Node.js 20 or higher. Run `npm install` once, then `npm run build` to build `assets/css/waterfall.min.css` and `assets/js/waterfall.min.js`, or `npm run dev` to rebuild them while you make changes.
