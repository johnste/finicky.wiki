Instead of using CommonJS (module.exports), it's recommended to use modern ECMAScript module syntax in your configuration file. Here's how to update your configuration:

❌ Don't use CommonJS syntax:
```js
module.exports = {
  defaultBrowser: "Firefox",
  // ... configuration
};
```

✅ Do use ECMAScript module syntax:
```
export default {
  defaultBrowser: "Firefox",
  // ... configuration
};
```