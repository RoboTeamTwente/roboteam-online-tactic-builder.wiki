# Writing code
[<< Back](Coding%20Conventions.md)

## Python and Django
Python code should conform to [PEP-8](https://www.python.org/dev/peps/pep-0008/),
which an be automatically enforced.


## HTML, CSS and JavaScript
HTML, CSS and JavaScript should be formatted accordingly to JetBrains's
default style guide, with some exceptions. These exceptions include:

* Line length limit: 80 characters (auto-enforced)
* Indentation: 2 spaces

To use it in WebStorm (or any other JetBrains program), do the following:

1. Download the [RoboSupportTeam default configuration file](../assets/xml/RoboSupportTeam%20Default.xml)
if it's not yet in your project.
1. Go to `Settings` > `Editor` > `Code Style`
1. Click the settings wheel and select `Import Scheme` > `IntelliJ IDEA code style XML`
![Install picture](../assets/img/convention_install_default.png)
1. Select the the XML file
1. When committing your code, select `Reformat code` or click `Code` >
`Reformat Code` manually each time before committing your code.

### HTML: Extra specification
HTML should conform to the strict version HTML (XHTML standard).

### JavaScript: Extra specification
JavaScript code should conform to the [Google JavaScript Style Guide](https://google.github.io/styleguide/jsguide.html),
except for the part about the Google-specific methods.