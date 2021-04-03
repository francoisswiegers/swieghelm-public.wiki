# redgnu-config

A Guice module for injecting typesafe configurations from property files using annotations.

* Use any property source, including .properties and .yaml. Add your own by implementing ConfigSource.
* Use the built-in property annotation, or use your own.
* Use the built-in type converters, or add your own.

## Injecting a property

Let's start with a simple YAML property file.

### YAML File

> boolean: true
> integer: 3
> float: 3.14
> text: This is a text sequence
> list:
>         - 1
>         - 2
>         - 3
> map:
>         1: 1
>         3: 9
>         2: 4
