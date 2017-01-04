# Welcome to the opmanager-batch wiki!

## First step
 
 Edit the file config/opmanager.php, replace the values with your opmanager rest api configuration, for example:

```php
return array(

    'apiUrl' => 'http://localhost:8000', // without trailing slash!!!
    'apiKey' => 'ca4cf9013a17775e38493a02551d8739' //without spaces!!

);
```
 That's it.

## Following commands are documented:

* [Supply devices](https://github.com/jinraynor1/opmanager-batch/wiki/supply-devices)
* [Supply custom monitors](https://github.com/jinraynor1/opmanager-batch/wiki/custom-monitors)
* [Discover interfaces](https://github.com/jinraynor1/opmanager-batch/wiki/Discover-interfaces)
* [Update interface templates](https://github.com/jinraynor1/opmanager-batch/wiki/update-interface-templates)