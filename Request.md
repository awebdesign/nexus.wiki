## Working with Request

The Request object facilitates working with native OpenCart request object decorating it with more elegant accesors and mutators and many new methods.

```
use Aweb\Nexus\Request;
```

## Request::method()
The `Request::method` method will return in uppercase the current request method [GET/POST]

## Request::get()
The `Request::get` method gets a value from any bag.
This method is mainly useful for libraries that want to provide some flexibility. If you don't need the
flexibility in controllers, it is better to explicitly get request parameters from the appropriate
public property instead (attributes, query, request).
Order of precedence: PATH (routing placeholders or custom attributes), GET, POST

## Request::set()
The `Request::set` method set value on request custom attributes bag.
## Request::post()
The `Request::post` method Retrieve a request payload item from the request. Get OpenCart `$request->post`[key]. If nothing found, default is returned instead
## Request::getScheme()
The `Request::getScheme` method Gets the request's scheme.
## Request::isSecure()
The `Request::isSecure` method checks whether the request is secure or not.
## Request::getPort()
The `Request::getPort` method return Request port
## Request::getQuery()
The `Request::getQuery` method returns OpenCart `$request->get` array
## Request::getQueryString()
The `Request::getQueryString` method returns query params as string
## Request::getHost()
The `Request::getHost` method returns server host
## Request::setMethod()
The `Request::setMethod` method call OpenCart `$request->server['REQUEST_METHOD'] = $method`
## Request::getMethod()
The `Request::getMethod` method returns OpenCart `$request->server['REQUEST_METHOD']`
## Request::server()
The `Request::server` method get OpenCart `$request->server[$key]` ?? $default
## Request::has()
The `Request::has` method Determine if the request contains a given input item key.
## Request::hasAny()
The `Request::hasAny` method call has foreach in array, returns at first true found
## Request::filled()
The `Request::filled` method Determine if the request contains a non-empty value for an input item. accept arrays too. Fails if at least one key is empty
## Request::anyFilled()
The `Request::anyFilled` method Determine if the request contains a non-empty value for an input item. accept arrays too. Pass if at least one key is filled
## Request::keys()
The `Request::keys` method Get the keys for all of the input and files. It calls an `array_keys(array_merge(request->attributes, OpenCart $request->post, OpenCart $request->get))`
## Request::all()
The `Request::all` method returns `array_merge(OpenCart $request->post, OpenCart `$request->get`, request->attributes)`;
## Request::input()
The `Request::input` method Get OpenCart `$request->post[$key] ?? default`
## Request::only()
The `Request::only` method Get a subset containing the provided keys with values from the input data.
## Request::except()
The `Request::except` method Get all of the input except for a specified array of items.
## Request::query()
The `Request::query` method Retrieve a query string item from the request. OpenCart `$request->get[key] ?? default`
## Request::merge()
The `Request::merge` method A way to set many custom attributes on request
## Request::old()
The `Request::old` method Get old input, aka privious OpenCart `$request->post[$key]`
## Request::validate()
The `Request::validate` method Validate the given request with the given rules.
## Request::back()
The `Request::back` method Redirect back to url where request come from