The plugin have a function include that removes the "W" logo incl. sub-links from the admin menu. However the plugin has a filter hook to change this action to leave the logo and his items. 

### How to
You should create a custom plugin, like the [how to to remove features](https://github.com/bueltge/wordpress-multisite-enhancements/wiki/Remove-features) of the plugin and add this small piece of code to change the default of the plugin to leave the 'W' logo.

### Example Code
```php
add_filter( 'multisite_enhancements_remove_wp_admin_bar', function() { return false; } );
```

### Screenshot Without W-logo

![Without W logo](https://raw.githubusercontent.com/bueltge/wordpress-multisite-enhancements/master/assets/noW.png)