Install Xcode, Xcode command line tools and yarn and then run commands:

```shell
    git clone https://github.com/johnste/finicky.git
    cd config-api
    yarn && yarn build
    cd ../finicky/Finicky
    xcodebuild clean build CODE_SIGN_IDENTITY="" CODE_SIGNING_REQUIRED=NO
```

When complete you'll find a freshly built **Finicky** app in
`build/release`.