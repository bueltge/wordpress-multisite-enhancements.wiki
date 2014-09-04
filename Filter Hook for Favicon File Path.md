On default checks the plugin the active Theme directory for the `favicon.ico`.

If you use a theme, there have a other structure or a Multisite with different Sites with the same theme, the use the filter hook fir define the favicon path. See the follow example. Use it to create a custom plugin for your requirements.

### Example Plugin

```php
/**
 * Plugin Name: Set my custom Favicon Path
 * Description: Filter the default favicon path for Multisite Enhancement
 * Version:     0.0.1
 * Author:      Frank Bültge
 * Author URI:  http://bueltge.de/
 */

add_filter( 'multisite_enhancements_favicon_path', 'fb_favicon_path' );
/**
 * Tell Multisite Enhancements plugin where to find favicon in Genesis child themes.
 *
 * @return string File path to favicon file.
 */
function fb_favicon_path() {
    return '/images/favicon.ico';
}
```

### Historie
Included via [Pull Request #6](https://github.com/bueltge/WordPress-Multisite-Enhancements/pull/6) by @GaryJones
Released in Version 1.0.5