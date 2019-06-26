Welcome to the Waterfall Wiki! Here you can find more information concerning the installation of the free Waterfall WordPress theme. 

## Installation
Download the ZIP file for the latest [release](https://github.com/makeitworkpress/waterfall/releases), rename the file to waterfall and upload it to your WordPress themes directory in your WordPress install. That wasn't too hard, wasn't it?

The Waterfall Theme has support for WooCommerce, Polylang and Elementor.

## Basic Settings
The Waterfall theme has basic options available in the options screen to allow you to add Google Analytics and perform basic optimizations. Find more information on the [Settings Wiki Page](https://github.com/makeitworkpress/waterfall/wiki/Basic-Settings).  


## Customization
The Waterfall theme has extensive settings in the customizer screen which allow you to customize lay-outs, colours and typography. These settings are automatically extended when new post types are registered. Find more information on the [Customization Wiki Page](https://github.com/makeitworkpress/waterfall/wiki/Customization).  


## Creating Content
The Waterfall theme adds additional options for each type of content. Find more information on Creating Content on the [Creating Content Wiki Page](https://github.com/makeitworkpress/waterfall/wiki/Creating-Content).


## Extending Waterfall
Find more information on extending the Waterfall theme within the [Filter and Action Hooks Wiki](https://github.com/makeitworkpress/waterfall/wiki/Filter-and-Action-Hooks) reference. Waterfall plays nicely together with the Elementor Page Builder Plugin and has hooks available to register new Elementor Widgets. 

Waterfall works by loading all its options, such as option screens, customizer options, post types, post meta boxes and so forth, from a configurations file found in the configurations folder of the theme.

Subsequently, Waterfall has some build in scripts to easily enqueue styles & scripts, register post types, register sidebars, register navigation menus and much more. This can all be done from hooking onto the configuration files.

In addition, you can easily add **custom post meta fields**, **options pages** and **customizer settings**. You can find more information on how to extend these configurations on the [Extending Configurations Wiki Page](https://github.com/makeitworkpress/waterfall/wiki/Extending-Configurations). 

There is also a [basic child-theme](https://github.com/makeitworkpress/waterfall-child) available for Waterfall, so you can easily customize the theme and add additional configurations.

### Dependencies
Waterfall Theme uses the following dependencies from Make it WorkPress:
* [WP Components](https://github.com/makeitworkpress/wp-components)
* [WP Config](https://github.com/makeitworkpress/wp-config)
* [WP Custom Fields](https://github.com/makeitworkpress/wp-custom-fields)
* [WP Enqueue](https://github.com/makeitworkpress/wp-enqueue)
* [WP Register](https://github.com/makeitworkpress/wp-register)
* [WP Router](https://github.com/makeitworkpress/wp-router)
* [WP Updater](https://github.com/makeitworkpress/wp-updater)

These dependencies are included using composer. For more details on the functioning of these dependencies, visit the repositories of the respective dependency.

### Alternate Template Structure
In contrary to how WordPress usually handles its templates files, Waterfall places all templates inside the templates folder. Please find the folder structure for the Waterfall theme below:
* Assets: Contains all assets, such as CSS and LESS files, JavaScript files and images.
* Classes: Contains all PHP classes, including the classes for booting the theme, and setting up modules.
* Classes\Views: Contains all the classes loading the data to be displayed in templates.
* Configurations: Contains the arrays with all options, meta and customizer configurations
* Functions: Contains procedural utility functions used by the theme.
* Templates: Contains all template files, such as index.php and search.php.
