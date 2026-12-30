# WPLMS Child Theme

> **📦 Archived.** WPGenius used this as the starting point for every new [WPLMS](https://wplms.io/) project until 2023. It is kept for reference and is no longer maintained. Check it against your current WPLMS and WooCommerce versions before you use it.

A starter child theme for the WPLMS learning management theme. It gives each project a tidy file structure, plus a set of performance, security and WooCommerce tweaks that most WPLMS course sites need, so a new project starts from the same baseline every time.

## Requirements

- WordPress with the **WPLMS** parent theme installed (folder name `wplms`)
- WooCommerce, if you sell courses (the WooCommerce tweaks below assume it)

## Installation

1. Download or clone this repository into `wp-content/themes/`, next to `wplms`.
2. Rename the folder and the **Theme Name** in `style.css` for the project.
3. Activate the child theme under **Appearance → Themes**.

## What it does out of the box

### Performance and security (`includes/security-actions.php`, `includes/theme-actions.php`)

- Removes the emoji scripts and styles, and their DNS prefetch
- Turns off oEmbed discovery and its REST route, and removes the RSD and REST links from `<head>`
- Hides the WordPress and Slider Revolution generator tags
- Disables XML-RPC
- Removes the block library CSS and uses the classic editor for all post types
- Hides the WPLMS About and Setup admin pages

### WooCommerce for course sales (`includes/woocommerce-actions.php`, `woocommerce/checkout/form-checkout.php`)

- New products are virtual by default, and each can be bought only once
- Removes order notes, product links and thumbnails in the cart and orders
- Skips the processing step, so paid course orders complete straight away
- Sends "Return to shop" to the all-courses page, and redirects the shop page there too
- Shows "Course" instead of "Product" on the front end, and relabels the tax line
- Overrides the checkout template with a two-column layout: billing details beside the order summary

### WPLMS emails (`includes/options.php`, `includes/wplms-actions.php`)

- Adds a **Reply-To email** field to the WPLMS email settings, and uses it as the reply-to address on BuddyPress emails, so student replies reach a real inbox

## File structure

| Path | What goes there |
|---|---|
| `functions.php` | Loads every file in `includes/` |
| `includes/theme-functions.php`, `theme-actions.php` | General theme helpers and hooks |
| `includes/wplms-functions.php`, `wplms-actions.php` | WPLMS-specific code |
| `includes/woocommerce-actions.php` | WooCommerce changes |
| `includes/security-actions.php` | Hardening and clean-up |
| `includes/admin-actions.php` | Admin styles |
| `includes/options.php` | Extra WPLMS settings |
| `includes/user-actions.php`, `ajax-actions.php`, `seo-actions.php` | Empty files, ready for project code |
| `includes/post-types/` | One file per custom post type (course, assignments and testimonials are empty stubs, loaded by `post-type.php`) |
| `includes/shortcodes/`, `includes/widgets/` | Shortcodes and widgets (empty starters) |
| `woocommerce/` | WooCommerce template overrides |
| `assets/js/custom.js` | Project JavaScript |

## Before you reuse it

- `is_wpg_user()` in `includes/theme-functions.php` checks for the WPGenius team's own login and email domain. Change or remove it for your project.
- Template overrides in `woocommerce/` may be out of date for newer WooCommerce versions. WooCommerce lists outdated overrides under **WooCommerce → Status**.

## License

[GPL-3.0](LICENSE)

Built by [WPGenius Solutions LLP](https://wpgenius.in) · [Makarand Mane](https://makarandmane.com)
