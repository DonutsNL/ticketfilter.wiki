This plugin currently does not have a config page. I might add it in the future (if i find time to do so). This document explains how to edit the matchstring to your environment.

# Locate the matchstring

* I assume you downloaded the plugin and placed it in the following directory: GLPI_HOME/marketplace/ticketfilter. 
* The file you are looking for is located in the src folder called: Filter.class.php. Be aware, this name might change in the future (and i might forget to update this page ;-).

* In the Filter.class.php locate [Line 63](https://github.com/DonutsNL/ticketfilter/blob/89a9d4f4fbd68b29eef99a029af6e65f07640512/src/Filter.class.php#L63)

* Line 63 should have a `**public constant**` named `**MATCHPATERNS**`.

# Changing the pattern to look for

* This line SHOULD contain an array ( [ ... ] ) containing the Regular Expression patterns you want to match.
* The plugin will itterate through all provided patterns, multiple are allowed.
* Each pattern is required to contain a named matchgroup, see provided examples (?<match>PATERN WE ARE LOOKING FOR).
* Expressions might be confusing and errorprone if you are not familiar with them, so please use the expression tester to validate if the pattern is matching the right stuff!

See the following link for an Example.


 