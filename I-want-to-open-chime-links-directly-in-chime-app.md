Initial URL: `https://chime.aws/00000`

Target URL: `chime://meeting?pin=00000`

Current configuration (not working):

module.exports = {
  defaultBrowser: "Google Chrome",
  handlers: [
        {
           match: "chime.aws/*",
           url: {
                host: "meeting?pin=",
                protocol: "chime"
                },
           browser: "Amazon Chime"
        }
  ]
};
           

Problem with initial slash passed as parameter before the numeric ID, need to remove the slash.

`2020-06-18 11:14:42 - Opens browser: Amazon Chime, url: chime://meeting?pin=/00000`