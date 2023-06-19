This plugin currently does not have a config page. I might add it in the future (if i find time to do so). This document explains how to edit the matchstring to your environment.

# Locate the matchstring

* I assume you downloaded the plugin and placed it in the following directory: GLPI_HOME/marketplace/ticketfilter. 
* The file you are looking for is located in the src folder called: Filter.class.php. Be aware, this name might change in the future (and i might forget to update this page ;-).
* Open the file with your fav editor (that should be Visual Studio Code ;-)
* Locate [Line 63](https://github.com/DonutsNL/ticketfilter/blob/89a9d4f4fbd68b29eef99a029af6e65f07640512/src/Filter.class.php#L63)
* Line 63 should have something called `public constant` named `MATCHPATERNS` looking all goofy. 

# Changing the pattern to look for

* !Important, do not to change anything outside the array brackets [].
* !Important, make sure the type remains an array [].
* !Important, the patern inside of the brackets should be wrapped in single quote slash your expression slash single quote ('/.../') looking like this 
  `= ['/ YOUR PATERN /','/YOUR NEXT PATERN/','/YOUR ADDITIONAL COOL PATERN/'];`
* The plugin will itterate through all provided patterns, multiple patterns are allowed.
* !important, Each pattern is required to contain a named matchgroup, see provided examples looking somthing like (**?<match>**PATERN).
* Expressions might be confusing and errorprone at first and if you are not familiar with them, so please use the expression tester https://regex101.com/ to build test and challange the pattern and variations that might occur.

## Valid example pattern with variations and common challanges.
https://regex101.com/r/XsdHhN/1

# Need help?

Got stuck, please report [an issue](https://github.com/DonutsNL/ticketfilter/issues) calling out for help. Maybe someone can help you (and I will if time allows).


 