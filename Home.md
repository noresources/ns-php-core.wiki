# NoreSources Core

Utility class collection.

## Installation
```
composer require noresources/ns-php-core ~2.0
```

## Features

* Containers
	* <code>[Container manipulation utility](Container)</code>
	* <code>[DataTree](DataTree)</code>. A key-value tree container
	* <code>[Stack](NoreSources/Container/Stack)</code> implementation.
* Type manipulation
	* [Type representation interfaces](TypeRepresentation). A set of interfaces to provide a generic API to get the [integer](NoreSources/IntegerRepresentation), [float](NoreSources/FloatRepresentation), [boolean](NoreSources/BooleanRepresentation) and [array](NoreSources/ArrayRepresentation) representation of an object.
	* [Type conversion utility](TypeConversion).
	* [Type description utility](TypeDescription). Provides informations on classes and other types with a common API.
* [Reflection](Reflection extension). Parse PHP file and PHPDoc comments.
* [Semantic version](SemanticVersion). Parse and compare semantic version numbers.



