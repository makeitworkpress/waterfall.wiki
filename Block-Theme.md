Waterfall is a classic PHP theme, where the layout is set in the customizer and changed with PHP hooks and child themes. Since version 4.0.0, Waterfall can also be used as a block theme. The layout of the whole site is then edited in the site editor, with block templates.

## Enabling the block theme
Enable **Block Theme** under the theme settings, General. The setting applies to the current site, so in a multisite network some sites can use the block theme and others the classic theme. When you disable the setting, the site uses the classic theme again, with its existing settings.

When the block theme is enabled:
* The site editor is available under Appearance, Editor, with the templates, template parts and styles of Waterfall.
* The Colors, Layout and Typography panels and the other Waterfall sections of the customizer are hidden, also those of Waterfall Reviews and Waterfall Events. Their saved values are no longer applied, but they are kept for when the block theme is disabled. The site identity, menus, widgets and the theme settings remain available.
* The Custom Fields meta box with the layout settings of posts and pages is hidden. Choose a template for a post or page in the editor instead.
* WooCommerce uses its own block templates instead of the PHP templates of the theme.

## Templates
The templates follow the default layout of the classic theme:

| Template | Used for |
| -------- | -------- |
| Index | The blog and any page without a more specific template. |
| All Archives | Category, tag, author, date and post type archives. |
| Search Results | Search results, with a search form. |
| Page: 404 | Pages that are not found, with a search form. |
| Single Posts | Single posts and post types without their own template, with the comments. |
| Pages | Pages. |
| Header and Footer | The template parts with the Header block (logo and header menu) and the Footer block (copyright and socket menu). |

Waterfall Reviews and Waterfall Events add the templates for single reviews and events, and for their archives and taxonomies.

The templates are built with the blocks of [WP Components](https://github.com/makeitworkpress/wp-components), so they have the same markup and styles as the classic theme:
* The **Header** and **Footer** blocks in the template parts contain the logo and header menu, and the copyright notice and socket menu. The Header block has settings for a fixed, transparent, headroom or shrinking header.
* The **Section** blocks are the title sections of posts, pages and archives (`main-header`) and the footer of posts (`main-footer`), with settings for their height, alignment and container. They contain blocks such as the title, image, breadcrumbs and comments.
* Groups with the classes of the theme, such as `main`, `main-content` and `components-container`, contain the content and posts blocks.

Each block can be moved, changed or replaced in the site editor, and other blocks can be added within the header, footer and sections. Blocks that display the data of a post, such as the title and content, show a placeholder when you edit a template, as there is no post to display.

## Styles
The theme stylesheet is used on the front-end and in the editor. The colors, typography and content widths of Waterfall are defined in its `theme.json`, and can be changed under Styles in the site editor.

The settings of the customizer for colors and typography are replaced by the styles of blocks:
* **All blocks of a type**, such as all headers, sections or menus: under Styles, Blocks in the site editor. For example the background of the header, the link color of menus or the typography of titles.
* **A single block**, such as the header in the Header template part or the title section of the Single Posts template: under Styles in the settings of the block. Blocks have text, background and link colors (with gradients), a background image, typography, margin, padding and borders. The header, footer and section blocks also have an overlay, rounded corners and a shadow.
* **Parts of a block** of Waterfall Reviews and Waterfall Events, such as the rating color, the background of the advantages and disadvantages or the registration button of events: under Styles, Part Styles in the settings of the block.

## Structured data
The structured data is the same as for the classic theme: one JSON-LD graph with the website, the organization, the webpage and the main post, completed by the blocks on the page. See the README of Waterfall.

## Child themes and developers
A child theme can add templates and template parts in its own `templates` and `parts` folders, or override those of Waterfall with files of the same name. A `theme.json` in the child theme is merged with the one of Waterfall. A child theme with its own `templates/index.html` is always a block theme.

The block theme can also be enabled or disabled from code, regardless of the setting:

```php
add_filter('waterfall_block_theme', '__return_true');
```

Child themes are loaded before Waterfall, so add this filter in the `functions.php` of the child theme or in a plugin. Use `wf_is_block_theme()` to check whether the block theme is enabled.

### How it works
WordPress considers a theme a block theme if it has a `templates/index.html` file. The same theme files are used by every site of a multisite network, so Waterfall does not contain this file. When the block theme is enabled, WordPress is pointed to the index template and `theme.json` in the `block-theme` folder of Waterfall, and the index template is registered from there. The other templates are in the `templates` folder, next to the PHP templates, and the template parts in the `parts` folder. Classic themes don't use these files.

The PHP hooks of the templates, such as `waterfall_before_post_content`, and the filters for the template data, such as `waterfall_content_header_args`, are only used by the classic theme. With the block theme, change the templates in the site editor instead.
