# Add custom Twig filters & functions

Twig Filters and Functions created here are passed through the more generic `addExtension` parameter provided by the Twig engine. Defined this way your custom filters should essentially be drag and drop throughout your Twig projects.

Symfony documentation: https://twig.symfony.com/doc/2.x/advanced.html#creating-an-extension

_Note: This example uses a 'filter' example but the process is the same for functions._

1. Duplicate `./App/TwigFilters/ExampleFilter.php` and name it `MyFilter.php`
2. Change the class name in `MyFilter.php` from `ExampleFilter` to `MyFilter`.
3. Change`exampleFilter` to `myFilter`.
4. Amend the `filter` function and return what you want to the appended to the provided $string (eg. Currently ' World`).
5. Amend the `./index.php` bootstrap file to include the new filter using the included example as a guide. (eg. require the `filter.php` file and then initialise it.)
6. Use your new filter in your patterns.