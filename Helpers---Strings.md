# Helpers - Strings
## (Laravel like methods)

### Str::after()
The `Str::after` method returns everything after the given value in a string. The entire string will be returned if the value does not exist within the string:
```
use Illuminate\Support\Str;

$slice = Str::after('This is my name', 'This is');

// ' my name'
```
### Str::afterLast()
The `Str::afterLast` method returns everything after the last occurrence of the given value in a string. The entire string will be returned if the value does not exist within the string:
```
use Illuminate\Support\Str;

$slice = Str::afterLast('App\Http\Controllers\Controller', '\\');

// 'Controller'
```
### Str::ascii()
The `Str::ascii` method will attempt to transliterate the string into an ASCII value:
```
use Illuminate\Support\Str;

$slice = Str::ascii('û');

// 'u'
```
### Str::before()
The `Str::before` method returns everything before the given value in a string:
```
use Illuminate\Support\Str;

$slice = Str::before('This is my name', 'my name');

// 'This is '
```
### Str::beforeLast()
The `Str::beforeLast` method returns everything before the last occurrence of the given value in a string:
```
use Illuminate\Support\Str;

$slice = Str::beforeLast('This is my name', 'is');

// 'This '
```
### Str::between()
The `Str::between` method returns the portion of a string between two values:
```
use Illuminate\Support\Str;

$slice = Str::between('This is my name', 'This', 'name');

// ' is my '
```
### Str::camel()
The `Str::camel` method converts the given string to camelCase:
```
use Illuminate\Support\Str;

$converted = Str::camel('foo_bar');

// fooBar
```
### Str::contains()
The `Str::contains` method determines if the given string contains the given value. This method is case sensitive:
```
use Illuminate\Support\Str;

$contains = Str::contains('This is my name', 'my');

// true
```
You may also pass an array of values to determine if the given string contains any of the values in the array:
```
use Illuminate\Support\Str;

$contains = Str::contains('This is my name', ['my', 'foo']);

// true
```
### Str::containsAll()
The `Str::containsAll` method determines if the given string contains all of the values in a given array:
```
use Illuminate\Support\Str;

$containsAll = Str::containsAll('This is my name', ['my', 'name']);

// true
```
### Str::endsWith()
The `Str::endsWith` method determines if the given string ends with the given value:
```
use Illuminate\Support\Str;

$result = Str::endsWith('This is my name', 'name');

// true
```
You may also pass an array of values to determine if the given string ends with any of the values in the array:
```
use Illuminate\Support\Str;

$result = Str::endsWith('This is my name', ['name', 'foo']);

// true

$result = Str::endsWith('This is my name', ['this', 'foo']);

// false
```
### Str::finish()
The `Str::finish` method adds a single instance of the given value to a string if it does not already end with that value:
```
use Illuminate\Support\Str;

$adjusted = Str::finish('this/string', '/');

// this/string/

$adjusted = Str::finish('this/string/', '/');

// this/string/
```
### Str::headline()
The `Str::headline` method will convert strings delimited by casing, hyphens, or underscores into a space delimited string with each word's first letter capitalized:
```
use Illuminate\Support\Str;

$headline = Str::headline('steve_jobs');

// Steve Jobs

$headline = Str::headline('EmailNotificationSent');

// Email Notification Sent
```
### Str::is()
The `Str::is` method determines if a given string matches a given pattern. Asterisks may be used as wildcard values:
```
use Illuminate\Support\Str;

$matches = Str::is('foo*', 'foobar');

// true

$matches = Str::is('baz*', 'foobar');

// false
```
### Str::isAscii()
The `Str::isAscii` method determines if a given string is 7 bit ASCII:
```
use Illuminate\Support\Str;

$isAscii = Str::isAscii('Taylor');

// true

$isAscii = Str::isAscii('ü');

// false
```
### Str::isUuid()
The `Str::isUuid` method determines if the given string is a valid UUID:
```
use Illuminate\Support\Str;

$isUuid = Str::isUuid('a0a2a2d2-0b87-4a18-83f2-2529882be2de');

// true

$isUuid = Str::isUuid('laravel');

// false
```
### Str::kebab()
The `Str::kebab` method converts the given string to kebab-case:
```
use Illuminate\Support\Str;

$converted = Str::kebab('fooBar');

// foo-bar
```
### Str::length()
The `Str::length` method returns the length of the given string:
```
use Illuminate\Support\Str;

$length = Str::length('Laravel');

// 7
```
### Str::limit()
The `Str::limit` method truncates the given string to the specified length:
```
use Illuminate\Support\Str;

$truncated = Str::limit('The quick brown fox jumps over the lazy dog', 20);
```
// The quick brown fox...
You may pass a third argument to the method to change the string that will be appended to the end of the truncated string:
```
use Illuminate\Support\Str;

$truncated = Str::limit('The quick brown fox jumps over the lazy dog', 20, ' (...)');

// The quick brown fox (...)
```
### Str::lower()
The `Str::lower` method converts the given string to lowercase:
```
use Illuminate\Support\Str;

$converted = Str::lower('LARAVEL');

// laravel
```
### Str::markdown()
The `Str::markdown` method converts GitHub flavored Markdown into HTML:
```
use Illuminate\Support\Str;

$html = Str::markdown('# Laravel');

// <h1>Laravel</h1>

$html = Str::markdown('# Taylor <b>Otwell</b>', [
    'html_input' => 'strip',
]);

// <h1>Taylor Otwell</h1>
```
### Str::mask()
The `Str::mask` method masks a portion of a string with a repeated character, and may be used to obfuscate segments of strings such as email addresses and phone numbers:
```
use Illuminate\Support\Str;

$string = Str::mask('taylor@example.com', '*', 3);

// tay***************
If needed, you provide a negative number as the third argument to the mask method, which will instruct the method to begin masking at the given distance from the end of the string:

$string = Str::mask('taylor@example.com', '*', -15, 3);

// tay***@example.com
```
### Str::orderedUuid()
The `Str::orderedUuid` method generates a "timestamp first" UUID that may be efficiently stored in an indexed database column. Each UUID that is generated using this method will be sorted after UUIDs previously generated using the method:
```
use Illuminate\Support\Str;

return (string) Str::orderedUuid();
```
### Str::padBoth()
The `Str::padBoth` method wraps PHP's str_pad function, padding both sides of a string with another string until the final string reaches a desired length:
```
use Illuminate\Support\Str;

$padded = Str::padBoth('James', 10, '_');

// '__James___'

$padded = Str::padBoth('James', 10);

// '  James   '
```
### Str::padLeft()
The `Str::padLeft` method wraps PHP's str_pad function, padding the left side of a string with another string until the final string reaches a desired length:
```
use Illuminate\Support\Str;

$padded = Str::padLeft('James', 10, '-=');

// '-=-=-James'

$padded = Str::padLeft('James', 10);

// '     James'
```
### Str::padRight()
The `Str::padRight` method wraps PHP's str_pad function, padding the right side of a string with another string until the final string reaches a desired length:
```
use Illuminate\Support\Str;

$padded = Str::padRight('James', 10, '-');

// 'James-----'

$padded = Str::padRight('James', 10);

// 'James     '
```
### Str::plural()
The `Str::plural` method converts a singular word string to its plural form. This function currently only supports the English language:
```
use Illuminate\Support\Str;

$plural = Str::plural('car');

// cars

$plural = Str::plural('child');

// children
```
You may provide an integer as a second argument to the function to retrieve the singular or plural form of the string:
```
use Illuminate\Support\Str;

$plural = Str::plural('child', 2);

// children

$singular = Str::plural('child', 1);

// child
```
### Str::pluralStudly()
The `Str::pluralStudly` method converts a singular word string formatted in studly caps case to its plural form. This function currently only supports the English language:
```
use Illuminate\Support\Str;

$plural = Str::pluralStudly('VerifiedHuman');

// VerifiedHumans

$plural = Str::pluralStudly('UserFeedback');

// UserFeedback
```
You may provide an integer as a second argument to the function to retrieve the singular or plural form of the string:
```
use Illuminate\Support\Str;

$plural = Str::pluralStudly('VerifiedHuman', 2);

// VerifiedHumans

$singular = Str::pluralStudly('VerifiedHuman', 1);

// VerifiedHuman
```
### Str::random()
The `Str::random` method generates a random string of the specified length. This function uses PHP's random_bytes function:
```
use Illuminate\Support\Str;

$random = Str::random(40);
```
### Str::remove()
The `Str::remove` method removes the given value or array of values from the string:
```
use Illuminate\Support\Str;

$string = 'Peter Piper picked a peck of pickled peppers.';

$removed = Str::remove('e', $string);

// Ptr Pipr pickd a pck of pickld ppprs.
```
You may also pass false as a third argument to the remove method to ignore case when removing strings.

### Str::replace()
The `Str::replace` method replaces a given string within the string:
```
use Illuminate\Support\Str;

$string = 'Laravel 8.x';

$replaced = Str::replace('8.x', '9.x', $string);

// Laravel 9.x
```
### Str::replaceArray()
The `Str::replaceArray` method replaces a given value in the string sequentially using an array:
```
use Illuminate\Support\Str;

$string = 'The event will take place between ? and ?';

$replaced = Str::replaceArray('?', ['8:30', '9:00'], $string);

// The event will take place between 8:30 and 9:00
```
### Str::replaceFirst()
The `Str::replaceFirst` method replaces the first occurrence of a given value in a string:
```
use Illuminate\Support\Str;

$replaced = Str::replaceFirst('the', 'a', 'the quick brown fox jumps over the lazy dog');

// a quick brown fox jumps over the lazy dog
```
### Str::replaceLast()
The `Str::replaceLast` method replaces the last occurrence of a given value in a string:
```
use Illuminate\Support\Str;

$replaced = Str::replaceLast('the', 'a', 'the quick brown fox jumps over the lazy dog');

// the quick brown fox jumps over a lazy dog
```
### Str::reverse()
The `Str::reverse` method reverses the given string:
```
use Illuminate\Support\Str;

$reversed = Str::reverse('Hello World');

// dlroW olleH
```
### Str::singular()
The `Str::singular` method converts a string to its singular form. This function currently only supports the English language:
```
use Illuminate\Support\Str;

$singular = Str::singular('cars');

// car

$singular = Str::singular('children');

// child
```
### Str::slug()
The `Str::slug` method generates a URL friendly "slug" from the given string:
```
use Illuminate\Support\Str;

$slug = Str::slug('Laravel 5 Framework', '-');

// laravel-5-framework
```
### Str::snake()
The `Str::snake` method converts the given string to snake_case:
```
use Illuminate\Support\Str;

$converted = Str::snake('fooBar');

// foo_bar

$converted = Str::snake('fooBar', '-');

// foo-bar
```
### Str::start()
The `Str::start` method adds a single instance of the given value to a string if it does not already start with that value:
```
use Illuminate\Support\Str;

$adjusted = Str::start('this/string', '/');

// /this/string

$adjusted = Str::start('/this/string', '/');

// /this/string
```
### Str::startsWith()
The `Str::startsWith` method determines if the given string begins with the given value:
```
use Illuminate\Support\Str;

$result = Str::startsWith('This is my name', 'This');

// true
```
If an array of possible values is passed, the startsWith method will return true if the string begins with any of the given values:
```
$result = Str::startsWith('This is my name', ['This', 'That', 'There']);

// true
```
### Str::studly()
The `Str::studly` method converts the given string to StudlyCase:
```
use Illuminate\Support\Str;

$converted = Str::studly('foo_bar');

// FooBar
```
### Str::substr()
The `Str::substr` method returns the portion of string specified by the start and length parameters:
```
use Illuminate\Support\Str;

$converted = Str::substr('The Laravel Framework', 4, 7);

// Laravel
```
### Str::substrCount()
The `Str::substrCount` method returns the number of occurrences of a given value in the given string:
```
use Illuminate\Support\Str;

$count = Str::substrCount('If you like ice cream, you will like snow cones.', 'like');

// 2
```
### Str::substrReplace()
The `Str::substrReplace` method replaces text within a portion of a string, starting at the position specified by the third argument and replacing the number of characters specified by the fourth argument. Passing 0 to the method's fourth argument will insert the string at the specified position without replacing any of the existing characters in the string:
```
use Illuminate\Support\Str;

$result = Str::substrReplace('1300', ':', 2); 
// 13:

$result = Str::substrReplace('1300', ':', 2, 0); 
// 13:00
```
### Str::title()
The `Str::title` method converts the given string to Title Case:
```
use Illuminate\Support\Str;

$converted = Str::title('a nice title uses the correct case');

// A Nice Title Uses The Correct Case
```
### Str::toHtmlString()
The `Str::toHtmlString` method converts the string instance to an instance of Illuminate\Support\HtmlString, which may be displayed in Blade templates:
```
use Illuminate\Support\Str;

$htmlString = Str::of('Nuno Maduro')->toHtmlString();
```
### Str::ucfirst()
The `Str::ucfirst` method returns the given string with the first character capitalized:
```
use Illuminate\Support\Str;

$string = Str::ucfirst('foo bar');

// Foo bar
```
### Str::upper()
The `Str::upper` method converts the given string to uppercase:
```
use Illuminate\Support\Str;

$string = Str::upper('laravel');

// LARAVEL
```
### Str::uuid()
The `Str::uuid` method generates a UUID (version 4):
```
use Illuminate\Support\Str;

return (string) Str::uuid();
```
### Str::wordCount()
The `Str::wordCount` method returns the number of words that a string contains:
```
use Illuminate\Support\Str;

Str::wordCount('Hello, world!'); // 2
```
### Str::words()
The `Str::words` method limits the number of words in a string. An additional string may be passed to this method via its third argument to specify which string should be appended to the end of the truncated string:
```

use Illuminate\Support\Str;

return Str::words('Perfectly balanced, as all things should be.', 3, ' >>>');

// Perfectly balanced, as >>>
```