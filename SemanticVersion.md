# Semantic version

The <code>[SemanticVersion](NoreSources/SemanticVersion)</code> class allow to parse, compare and manimulate [semantic version numbers](https://semver.org/)

## Example

```php
$sv = new SemanticVersion ('1.2.3-alpha+20180714');
echo ($sv->major); // "1"
echo ($sv->prerelease); // "alpha"
echo ($sv->slice ("major", "patch")); // "1.2.3"
echo ($sv->getIntegerVValue()); // 10203 (10000 * major + 100 * minor + patch)

$higher = new SemanticVersion ("2.1.0");
echo (SemanticVersion::compareVersion ($sv, $higher)); // a value < 0
``` 

