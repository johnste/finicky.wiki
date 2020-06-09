# Matching urls

```js
module.exports = {
  defaultBrowser: "Google Chrome",
  rewrite: [
    {
      match: *MATCHER*,
      url: "http://example.com",
    },
  ],
  handlers: [
    {
      match: *MATCHER*,
      browser: "Safari",
    },
  ],
};
```

A handler or url rewrite always begins with a matcher. There are a couple of different ways to match a url:
1. A string match for the complete url (subject to change)

```js
  match: "http://example.com/path?query" // Only matches that exact url`
```

2. A regular expression
```js
  match: "http://example.com/path?query" // Only matches that exact url`
```
3. A function that accepts some arguments

# Changing requested urls

# Selecting a browser