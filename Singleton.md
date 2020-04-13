# Singleton pattern utilities

The <code>[SingletonTrait](NoreSources/SingletonTrait)</code> trait adds a static, unique instance of the owning class.

```
class Manager
{
	use SingletonTrait; 
	function text () { echo $text; }
	public function __construct () { $this->text = "Useless class member"; }
	
	private $text;
} 

Manager::getInstance()->text ();
```
