Feel free to add your own ideas for how to use Finicky.

### Force https for all urls
```js
{
  match: ({ url }) => url.protocol === "http",
  url: {
    protocol: "https"
  }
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
  match: "amazon.com*",
  url: {
    host: "smile.amazon.com"
  }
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
### Open Trello links in Trello app
```js
{    
   match: finicky.matchDomains(["trello.com"]),
   url: ({ url }) => ({
      ...url,
      protocol: "trello"
   })
}
```

### Open Spotify links in Spotify app
```js
{
  match: "open.spotify.com*",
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

### Open Apple Music links in the Music app
```js
handlers: [
    {
        // Open Apple Music links directly in Music.app
        match: [
            "music.apple.com*",
            "geo.music.apple.com*",
        ],
        url: {
            protocol: "itmss"
        },
        browser: "Music",
    },
],
```

### Open Microsoft Teams links in the native app

```js
handlers: [
    {
      match: finicky.matchHostnames(['teams.microsoft.com']),
      browser: 'com.microsoft.teams',
      url({ url }) {
        return {
          ...url,
          protocol: 'msteams',
        };
      },
    },
],
```