## API

~~~javascript

api.defaultBrowser(browser)
// Set the default browser to use when no other browser matches

api.config(config)
// Set the config to use when selecting browser. The config argument is an object
// keyed by browser bundle identifier containing arrays of regular expression
// patterns.
// 
// Example:
// data = {
//   "com.google.Chrome": ["example\.com"],
//   "org.mozilla.firefox": ["zombo\.com", "^https?:\/\/github\.com"],
// }
//
//

api.onUrl(handler)
// Add url handler that is triggered whenever an url is opened. The handler 
// receives the url about to be opened and returns a new rewritten url.
~~~
