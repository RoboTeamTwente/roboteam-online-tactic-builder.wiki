# Documenting code
[<< Back](Coding%20Conventions.md)

## General

#### File header
Each file should have a file header, containing:

* A description of the functionality of the file/class
* The name of the author
* Some sort of copyright notion

*Example:*

```
#!python

#
# Modeling class for a dangerous robot
#
# Created by Dirk Koelewijn <d.koelewijn@student.utwente.nl> for the
# RoboTeam Twente as part of the Design Project for the Bachelor
# Technical Computer Science of the University of Twente.
#
# All Rights Reserved.
#

...
```

#### Functions/Methods
Each function or method should have a documentation explaining:

* What the function or method is supposed to do
* An explanation of the arguments (if applicable)
* An explanation of what it returns (if applicable)
* An explanation of which errors can be thrown (if applicable)

## Python and Django
Python functions/methods should be documented according to the
[PEP-257](https://www.python.org/dev/peps/pep-0257/) standard.

## HTML and CSS
HTML and CSS statements can be made extra clear using comments. There
are however no rules for this.

## JavaScript
JavaScript methods should be documented using [JSDoc](https://www.jetbrains.com/help/webstorm/creating-jsdoc-comments.html)