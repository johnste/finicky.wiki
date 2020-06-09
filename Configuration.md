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
1. ### A string match for the complete url (subject to change)

```js
  match: "http://example.com/path?query" // Only matches that exact url`
```

2. ### A regular expression
```js
  match: /^https?:\/\/example\.com/.*$/ // Matches anything the Regular Expression matches
```

3. ### A function that accepts some arguments. The full parameter description for functions is available [here](https://github.com/johnste/finicky/wiki/Function-parameters)
```js
  match: ({ url }) => url.host === "example.com"
```

4. ### Or, an array with any combination of the above
```js
  match: ["https://example.com", /^http:\/\/example.(org|com)\/.*/]
```

# Changing requested urls

# Selecting a browser