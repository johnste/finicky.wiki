## Javascript API

~~~javascript

finicky.setDefaultBrowser(String browser)
// Set the default browser to use when no other browser matches

finicky.onUrl(function handler, Object options, Object strategy)
// Add url handler that is triggered whenever an url is opened. The handler 
// receives the url about to be opened. 
//
// options contains:
// {
//   String sourceBundleIdentifier // Bundle identifier of the application that triggered the url opening
//   Object flags { // Object with boolean flags for modifier keys being pressed or not: 
//      shift: Boolean
//      alt: Boolean
//      ctrl: Boolean
//      cmd: Boolean
//   }
// }
//
// strategy is and object containing the currently active strategy
//
// Returns object:
//
// var strategy = {
//   String url // New url to use
//   String bundleIdentifier OR Array bundleIdentifiers // Bundle identifier of desired process to spawn. If multiple bundle identifiers are supplied, finicky opens the url in the first one that is running. If none are running, the first one in the array is started.
//   Boolean openInBackground // true = Open the link in the background (do not activate the browser window), false = Activate the browser, null = Use default
// }
//

finicky.log(String message)
// logs the string to /private/var/log/system.log
~~~

### Bundle identifiers

Finicky identifies browsers by their bundle identifier. These are bundle identifiers for common browsers:

| Browser                   | Bundle Identifier                   |
|---------------------------|-------------------------------------|
| Google Chrome             | com.google.Chrome                   |
| Google Chrome Canary      | com.google.Chrome.canary            |
| Opera                     | com.operasoftware.Opera             |
| Mozilla Firefox           | org.mozilla.firefox                 |
| Firefox Developer Edition | org.mozilla.firefoxdeveloperedition |
| Safari                    | com.apple.Safari                    |
| Brave                     | com.electron.brave                  |
| Brave Developer           | com.brave.Browser.dev               |

To find a browsers Bundle Identifier, for example Safari, execute in Terminal:

`mdls -name kMDItemCFBundleIdentifier -r /Applications/Safari.app`
