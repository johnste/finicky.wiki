Feel free to add your own ideas for how to use Finicky.

Schema of the url object can be found in source code : https://github.com/johnste/finicky/blob/36301891ad99a9fb84b8c62d93a430c1d617d295/Finicky/Finicky/finickyConfigAPI.js#L237

## Rewrites

### Force https for all urls
```js
{
  match: ({ url }) => url.protocol === "http",
  url: ({ url }) => ({
    ...url,
    protocol: "https"
  })
}
```

### Matching an array of multiple apps
```js
{
    // Open any link clicked in Mail & Outlook in Google Chrome
    match: ({ sourceBundleIdentifier }) =>
     ["com.apple.mail","com.microsoft.Outlook"].includes(sourceBundleIdentifier),
    browser: "Google Chrome"
}
```

### Replace domain of urls to amazon.com with smile.amazon.com
```js
{    
  match: finicky.matchDomains(["amazon.com"]),
  url: ({ url }) => ({
    ...url,
    host: "smile.amazon.com"
  })
}
```

### Remove all marketing/tracking information from urls
```js
{
  match: ({ url }) => (url.search.includes("utm_")),
  url({ url }) {
    const search = url.search.split('&').filter(part => !part.startsWith("utm_"));
    return {
      ...url,
      search: search.join('&')
    }
  }
}
```

### Redirect google links to duckduckgo.com
```js
{
  match: finicky.matchDomains(["google.com"]),
  url: "https://duckduckgo.com"
}
```

## Handlers

### Open Spotify links in Spotify app
```js
{
  match: finicky.matchDomains("open.spotify.com"),
  browser: "Spotify"
}
```

### Open Zoom links in Zoom app
```js
{
  match: /zoom.us\/j\//,
  browser: "us.zoom.xos"
}
```

### Open links of example.com including 'Finicky' in the path
```js
{
  match: ({ url }) => url.host.includes("example.com") && url.pathname.includes("Finicky"),
  browser: "us.zoom.xos"
}
```