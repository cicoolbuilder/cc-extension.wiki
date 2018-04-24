# cc-extension documentation

### Table of Content

* [Extension Structure](https://github.com/cicoolbuilder/cc-extension/wiki/Extension-Structure)


for now provides various functions for such purposes

### function for load library 
> `app()->load->library('cc_html');` 
// you can load library from application/libraries or myextension/libraries

### function for register script file
> `app()->cc_html->registerScriptFile('alert("hello")', "script");` 
// you can fill parameter 2 to file if you load javascript resorce from url 
>
> `app()->cc_html->registerScriptFile('http://example.com/js/script.js', "file");` 