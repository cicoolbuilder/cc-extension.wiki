# cc-extension documentation

### Table of Content

* [Extension Structure](https://github.com/cicoolbuilder/cc-extension/wiki/Extension-Structure)


untuk saat ini menyediakan berbagai fungsi untuk keperluan seperti 

### fungsi for load library 
> `app()->load->library('cc_html');` 
// you can load library from application/libraries or myextension/libraries

### function for register script file
> `app()->cc_html->registerScriptFile('alert("hello")', "script");` 
// you can fill parameter 2 to file if you load javascript resorce from url 