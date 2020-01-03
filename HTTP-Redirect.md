Angular specifies that all [routed apps must fallback to index.html](https://angular.io/guide/deployment#fallback).

To achieve this in deviceWISE you must modify the file `deviceWISE\Runtime\dwcore\dwcore.properties`
Add this line to the bottom of the properties file.

`httpsvr.404.redirect=/index.html`
