# noresources/ns-php-core

## Installation
```
composer require noresources/ns-php-core ~2.0
```

## Features
### Type representation interfaces and TypeConversion utility class
A set of interfaces to provide a generic API to get the integer, float, boolean and array representation of an object.
#### Sneak peek
```php
class Three implements IntegerRepresentation, StringRepresentation {
 
 // IntegerRepresentation
 public function getIntegerValue () {
  return 3;
 }
 // StringRepresentation is just a syntactic sugar to indicates the object implements the __toString magic method
 public function __toString () {
  return 'three';
 }
}
$t = new Three();
if ($t instanceof StringRepresentation) 
  echo (\strval ($t) . PHP_EOL); // "three"
if ($t instanceof IntegerRepresentation)
  echo ($t->getIntegerValue () . PHP_EOL); // 3

// Or using TypeConversion
echo (TypeConversion::toString ($t) . PHP_EOL); // "three"
```

### Type description utility
### Container manipulation utility
### Data tree
### Semantic version
### Singleton trait


