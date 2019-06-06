## I want to use the `sourceBundleidentifier` option, but I don't know what bundle id to listen to.

You can add a matcher (save it as the first one to be sure) that will log out the source bundle identifier as a notification message or a log message. Example:

```js
module.exports = {
  // ...
  handlers: [ {
    match: ({ sourceBundleIdentifier }) => {
      finicky.notify(sourceBundleIdentifier);
      finicky.log(sourceBundleIdentifier);
    },
    browser: "Google Chrome",
  }]
}
```