=== WP Full Screen Search ===
Contributors: mayankmajeji, ThemeMantis
Tags: ajax search, custom search, search, search form, wordpress search
Requires at least: 4.7
Tested up to: 7.2
Requires PHP: 5.2
Stable tag: 1.1.1
License: GPLv2 or later
License URI: http://www.gnu.org/licenses/gpl-2.0.html

Turn your site's WordPress search into a full-screen search overlay, with your own colors and placeholder text.

== Description ==

WP Full Screen Search turns your site's default WordPress search form into a full-screen overlay. When a visitor clicks into search, the page steps back and the search box takes the whole screen, so they can focus on finding what they came for.

It works with the search form your theme already uses. There is nothing to place or embed.

Under Settings > WP Full Screen Search you can change:

* The overlay background color
* The search box background and text colors
* The placeholder text and its color
* The close button's colors and shape (round or square)

= Credits =

Built and maintained by <a href="https://mayankmajeji.com/" rel="friend" title="Mayank Majeji">Mayank Majeji</a>, co-founder of <a href="https://pluginauditor.com/" rel="friend">Plugin Auditor</a> and <a href="https://unmaskwp.com/" rel="friend">UnmaskWP</a>.

= More free plugins by the author =

* <a href="https://wordpress.org/plugins/ultimate-auditor/">Ultimate Auditor</a>: check the plugins on your site for security and quality issues, from your WordPress admin.
* <a href="https://wordpress.org/plugins/smart-captcha-alternative-with-cloudflare-turnstile/">Smart CAPTCHA Alternative with Cloudflare Turnstile</a>: stop form spam with Cloudflare Turnstile.
* <a href="https://wordpress.org/plugins/menupilot/">MenuPilot</a>: import and export menus, with a preview first.

If this plugin helps you, a rating on WordPress.org helps others find it.

== Installation ==

1. Install WP Full Screen Search plugin by uploading the `wp-full-screen-search` directory to the `/wp-content/plugins/` directory.
2. Activate WP Full Screen Search through the `Plugins` menu in WordPress.
3. Change Colors from `Settings > WP Full Screen Search` menu (Optional Step).
4. Navigate to your WordPress website and click on the WordPress search form to see the magic.

== Screenshots ==

1. Settings Page in Admin Dashboard
2. Full Screen Search Overlay Form

== Frequently Asked Questions ==

= How do I use it? =

Activate the plugin. Your site's search form opens as a full-screen overlay straight away. Colors and placeholder text are optional, under Settings > WP Full Screen Search.

= Can I change the colors? =

Yes. You can set the overlay background, the search box background and text, the placeholder and the close button colors from the settings page.

= Can I change the placeholder text? =

Yes, from the same settings page.

== Changelog ==

= 1.0 =
* Initial version

= 1.0.1 =
* Bug fixed
* Tested with WordPress version 6.5.3

= 1.1 =
* Escaped output to enhance security

= 1.1.1 =
* Fixed: the search overlay opens full screen again. Since version 1.1, browsers ignored the plugin's stylesheet.
* Fixed: saving the settings without choosing colors no longer makes the overlay see-through. The default colors are used.
* Fixed: colors with transparency, chosen with the slider, are now saved.
* Fixed: quotes in the placeholder text no longer get a backslash.
* Fixed: the welcome notice stays closed after you dismiss it.
* Fixed: PHP deprecation notices on the settings page with PHP 8.2 and higher.
* Removed debug messages from the browser console.
* Requires WordPress 4.7 or higher.
* Tested up to WordPress 7.2.
