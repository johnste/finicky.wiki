## API

~~~javascript

finicky.defaultBrowser(String browser)
// Set the default browser to use when no other browser matches

finicky.onUrl(function handler)
// Add url handler that is triggered whenever an url is opened. The handler 
// receives the url about to be opened and returns an object:
//
// var strategy = {
//   url: url // New url to use
//   bundleIdentifier: null // Bundle identifier of desired process to spawn
// }
//
~~~

### Bundle identifiers

Finicky identifies browsers by their bundle identifier. These are bundle identifiers for common browsers:

| Browser              | Bundle Identifier        |
|----------------------|--------------------------|
| Google Chrome        | com.google.Chrome        |
| Google Chrome Canary | com.google.Chrome.canary |
| Opera                | com.operasoftware.Opera  |
| Mozilla Firefox      | org.mozilla.firefox      |
| Safari               | com.apple.Safari         |