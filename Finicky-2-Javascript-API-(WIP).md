```js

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
      value: "Google Chrome"
    },
    {
      // Open a specific url in a browser
      match: ["https://specificwebsite.com", "https://otherwebsite.com"],
      value: {
        value: browser.chromeCanary,
      }
    },
    {
      // Rewrite bing.com to duck.com
      match: "https://bing.com",
      value: {
        value: "Safari",
        url: "https://duck.com"
      }
    }
  ]
}
```