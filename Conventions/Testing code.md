# Testing code
[<< Back](Coding%20Conventions.md)

Testing is highly important. Without sufficient tests, functionality
**will not be merged** into `develop`, `release-*` or `master` branches.

## Back-end
For the back-end, the following conventions should be followed regarding
testing:

* Each method with some complexity (not a get/set method) should have at
least one unit test.
* Unit tests should cover each line of each method with some complexity.
* The back-end has a test-coverage of at least 70% and preferably above
80%.
* Preferably, each class has a test coverage of over 80%.

## Front-end
All basic user actions regarding building a role and/or play or running
simulations should be tested using Selenium.
