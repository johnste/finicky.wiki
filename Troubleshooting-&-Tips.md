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


You can also directly query the bundle identifier from an application using the mdls(1) command:
```
Mac:~ me$ mdls /Applications/iPhoto.app | grep kMDItemCF
kMDItemCFBundleIdentifier           = "com.apple.iPhoto"
```

(credit to [Mike Bradshaw](https://apple.stackexchange.com/questions/115947/locating-an-app-by-its-bundle-identifier-from-the-command-line))