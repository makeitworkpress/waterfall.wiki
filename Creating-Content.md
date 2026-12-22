You edit posts, pages and other content in the WordPress dashboard. Waterfall adds settings to change the layout of each post or page.

With the [block theme](https://github.com/makeitworkpress/waterfall/wiki/Block-Theme) enabled, these settings are hidden. Select a template for a post or page in the editor, and change the templates in the site editor.

## Custom Fields in Posts and Pages
Waterfall adds a **Custom Fields** meta box to posts, pages and the other public post types that are known to the theme. With The Events Calendar active, events get the meta box as well, with fewer settings. The settings are saved in the `waterfall_meta` post meta.

### Layout
* **Fullwidth Main Content:** makes the main content fullwidth, without padding and sidebars. Useful if you use a page builder.
* **Header Transparency:** gives this post or page a transparent header.
* **Disable Header:** hides the main header of the site, which usually contains the navigation.
* **Disable Footer:** hides the main footer of the site.
* **Disable Title Section:** hides the title section, which shows elements such as the title and the featured image.
* **Disable Sidebar:** hides the sidebar.
* **Disable Related Section:** hides the related posts and the post navigation.
* **Disable Content Footer:** hides the footer of the post or page, which shows elements such as the comments and the author.

The elements that are shown in each section, such as the featured image, sharing buttons or related posts, are set per post type in the [customizer](https://github.com/makeitworkpress/waterfall/wiki/Customization).

### Title Section
* **Subtitle:** an optional subtitle, displayed under the title. Shortcodes are supported.
* **Buttons:** buttons with a text and a link, displayed under the title and subtitle. The first button is styled as primary button, the other buttons as secondary buttons.
* **Custom Background:** a custom background for the title section.
* **Custom Text Color:** the text color for the title section.
* **Overlay Color:** an overlay color for the title section, for example to display text clearly on a featured image.

## Elementor
If Elementor is active, the layout settings are also available in the page settings of the Elementor editor, under Layout Settings. The settings are synchronized: changes made in the Elementor editor are saved to the Waterfall settings, and the other way around. If a disabled section does not reappear in the editor, reload the editor after saving.

## Empty Page template
Pages can use the **Empty Page** template, which only displays the content of the page, without the header, footer and title section of the theme. This is useful for pages that are built completely with a page builder.

## Lightbox
If the lightbox is enabled in the customizer (General, Enable Lightbox for Linked Images), links to images open in a lightbox. The images can be browsed with the previous and next buttons or the arrow keys: images within a gallery are browsed together, as are the other linked images on the page. Product galleries of WooCommerce, which have their own lightbox setting, and links that Elementor opens in its own lightbox are left out.

## Blocks
Besides the blocks of WordPress, the block editor contains the atoms and molecules of WP Components as blocks, in the Components: Atoms and Components: Molecules categories. See [Using Atoms & Molecules](https://github.com/makeitworkpress/waterfall/wiki/Using-Atoms-&-Molecules) for more information.

## Adding new custom fields
As a developer, you can add your own custom fields to posts or pages. See [Extending Configurations](https://github.com/makeitworkpress/waterfall/wiki/Extending-Configurations) for more information.
