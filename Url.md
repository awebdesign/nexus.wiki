## Working with Url

```
use Aweb\Nexus\Url;
```
## Url::route()
The `Url::route` method is using default OpenCart Url composer object for creating routes, with few mentions:
- it will automatically add `token/user_token` as query on Admin routes (cross OpenCart version)
- it accepts an associative array as second parameter for query string
- passing a third parameter as `true` value will reverse the composed route type (if you are on Catalog, will generate an Admin route and if you are on Admin, will generate a Catalog route).
- it returns html_entity_decoded string.
## Url::redirectTo()
The `Url::redirectTo` method is called for internal redirecting. It will call `Url::route` with given parameter then redirect to it using specified redirect code, default 302.
## Url::redirect()
The `Url::redirect` method accepts an explicit url as parameter