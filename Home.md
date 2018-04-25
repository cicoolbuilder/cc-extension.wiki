# cc-extension documentation

### Table of Content

* [Extension Structure](https://github.com/cicoolbuilder/cc-extension/wiki/Extension-Structure)


for now provides various functions for such purposes

### function for load library 
```php
app()->load->library('cc_html');
```
you can load library from `application/libraries` or `myextension/libraries`

### function for register script file
```php
app()->cc_html->registerScriptFile('alert("hello")', "script"); 
```
you can fill parameter 2 to file if you load javascript resorce from url 

```php
app()->cc_html->registerScriptFileBottom('http://example.com/js/script.js', "file"); 
```

### function for register css file
```php
$base_url_extension = url_extension(basename(__DIR__)); 
app()->cc_html->registerCssFile($base_url_extension . 'asset/css/main.css'); 
```

### function for register menu
```php

cicool()->addMenu(cicool()::ADMIN_SIDEBAR_MENU, [
    'label'         => 'My Extension',
    'type'          => 'menu',
    'icon_color'    => '',
    'link'          => ('unique-url-myextension'),
    'icon'          => 'fa fa-black-tie',
    'menu_type_id'  => cicool()::TYPE_MENU
])->addSubMenu([
        'label'         => 'list invoices',
        'type'          => 'menu',
        'icon_color'    => '',
        'link'          => ('invoice'),
        'icon'          => 'fa fa-user',
    ]);

```

`menu_type_id` can filled `cicool()::TYPE_MENU` or `cicool()::TYPE_LABEL`


### function for option

#### add option
```
cicool()->addOption($option_name, $option_value)
```
return `boolean`

#### get option
```
cicool()->getOption($option_name, $default)
```
return option value if not exist retur default parameter

#### set option
```
cicool()->setOption($option_name, $option_value)
```
return `boolean` if not exist option will be insert new data 

#### delete option
```
cicool()->deleteOption($option_name)
```
return boolean 

#### option exists
```
cicool()->optionExists($option_name)
```
if not exist return is `false`, if exists return option value