The theme settings can be found under **Waterfall** in the admin menu of your dashboard, at `/wp-admin/admin.php?page=waterfall_options`. Only users that can manage options can access this page. Layout settings are not found here, but in the [customizer](https://github.com/makeitworkpress/waterfall/wiki/Customization).

## General
* **Block Theme:** turns Waterfall into a block theme for this site. The layout of the whole site is then edited in the site editor, and the layout, color, typography and social media settings of the customizer and the layout settings of posts are no longer used. See [Block Theme](https://github.com/makeitworkpress/waterfall/wiki/Block-Theme).
* **Customizer Post Types:** the post types that get layout settings in the customizer and their own sidebars under Widgets. By default, these are posts and pages, and reviews and events if the Waterfall Reviews or Waterfall Events plugin is active.
* **Enable ElasticPress for Related Posts:** finds the related posts of a post with ElasticPress. This requires ElasticSearch and the ElasticPress plugin.

### Integrations
* **Google Analytics Tracking ID:** loads the Google Analytics script (gtag.js) with this ID, with IP anonymization enabled.
* **Google Maps API Key:** used by the map component of WP Components and by extensions of Waterfall to display Google Maps.
* **CloudFlare Analytics Token:** loads Cloudflare Web Analytics with this token. You can find the token in the JS snippet that Cloudflare provides.

### Structured Data
* **Structured data for Website Representation:** whether the website represents an organization or a person in the structured data (JSON-LD), with the name and logo of the site. Select None to leave it out.
* **Disable Structured Data:** removes the structured data of the webpage and the post for the selected post types, for example if a plugin already adds it.

## Advanced
* **Synchronize Settings:** on a multisite network, copies the theme settings and the customizer settings of the current site to all other sites in the network that use the same theme. Only network administrators can do this.
* **Theme Optimizations:** optimizations by [WP Optimize](https://github.com/makeitworkpress/wp-optimize) to improve the loading performance. Some of these can break functionality, as indicated by their labels. The available optimizations are:
  * Defer CSS and defer JavaScript loading
  * Disable the theme and plugin editor
  * Disable block styling, emoji, feeds, the heartbeat or slow down the heartbeat
  * Move jQuery to the footer, disable jQuery or disable jQuery Migrate
  * Disable RSD, WordPress shortlinks and the WLW manifest
  * Remove the WordPress version numbers from scripts and the WordPress version from the front-end
  * Limit post revisions to 5
  * Disable comments, only enqueue the comment JavaScript on pages with comments, and remove additional styling for comments
  * Disable embed scripts, disable XMLRPC and block external HTTP requests

## Types
In this tab, you can register custom post types and taxonomies without code.
* **Custom Post Types:** add a row for each post type, with a singular name, a plural name, a slug and optionally a [dashicon](https://developer.wordpress.org/resource/dashicons/). Post types have an archive, are available in the block editor and support a title, the editor, an excerpt, a featured image, comments and an author. The slug is also the name of the post type, so if you change it, existing posts keep the old post type and are no longer shown.
* **Custom Taxonomies:** add a row for each taxonomy, with a singular name, a plural name, a slug, the post types it belongs to and whether it is hierarchical (like categories).

Rows without a singular name, plural name or slug are skipped, and taxonomies need at least one post type. After adding a post type, save the permalinks under Settings, Permalinks if its posts are not found. To show a new post type in the customizer, add it under Customizer Post Types.

## Retrieving Options
If you are developing and need the options, retrieve them with the `wf_get_data()` utility function of the theme:

```php
// All options
$options = wf_get_data('options');

// A single option
$analytics = wf_get_data('options', 'analytics');

// Multiple options, returned as an array with these keys
$options = wf_get_data('options', ['analytics', 'cf_analytics']);
```

The options are saved in the `waterfall_options` option, so `get_option('waterfall_options')` works as well.

## Extending Options
The options page is created with [WP Custom Fields](https://github.com/makeitworkpress/wp-custom-fields). You can add your own sections and fields to it, as explained on the [Extending Configurations](https://github.com/makeitworkpress/waterfall/wiki/Extending-Configurations) page.
