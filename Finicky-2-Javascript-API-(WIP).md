```js

// The API for finicky 2 is still a work in progress and might change or break without notice. 

var browser = {
  helium: 'com.JadenGeller.Helium',
  chrome: 'com.google.Chrome',
  chromeCanary: 'com.google.Chrome.canary',
  spotify: 'com.spotify.client',
  twitter: 'com.twitter.twitter-mac',
  safari: 'com.apple.Safari'
};

module.exports = {
  defaultBrowser: "com.google.Chrome",
  options: {
    hideIcon: false,
  },
  handlers: [
    {
      // Always open social media sites in Chrome
      match: /^https?:\/\/(youtube|facebook|twitter|linkedin|keep\.google)\.com/,
      browser: "Google Chrome"
    },
    {
      // Open a specific url in a browser
      match: ["https://specificwebsite.com", "https://otherwebsite.com"],
      browser: browser.chromeCanary,
    },
    {
      match: "https://bing.com",
      browser: "Safari"
    }
  ]
}
```