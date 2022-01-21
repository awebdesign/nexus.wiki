## Working with Config

```
use Aweb\Nexus\Config;
```

An wraper class to facilitate working with OpenCart config object. Dot notation accessors and mutators are supported.

## Config::get()
The `Config::get` method gets specified key from OpenCart config, using also dot notation. If you have a json on a config, you can now access its keys at any depth
## Config::set()
The `Config::set` method call $registry->config->set($value); If key is an associative array, call set foreach (key => value) of this array. You can pass a dot access string as key too
## Config::all()
The `Config::all` method calls OpenCart `model_setting_setting->getSetting($code)`. Returns array of settings for module_code, or empty array if none found