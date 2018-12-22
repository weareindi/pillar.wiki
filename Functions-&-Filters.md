# Add custom Twig filters & functions

_Note: This example uses a 'filter' example but the process is the same for functions._

1. Duplicate `./filters/ExampleFilter.php` and name it `MyFilter.php`
2. Change the class name in `MyFilter.php` from `ExampleFilter` to `MyFilter`.
3. Amend the `filterName` method return to suit (eg. `return 'myFilter`).
4. Amend the `filterFunction` return to do what you want to the provided $string.
5. Amend the `./filters.php` bootstrap file to include the new command using the included example as a guide. (eg. require the `filter.php` file and then initialise it.)
6. Use your new filter in your patterns.