# Welcome to the RNSignUp wiki!

# Troubleshoot
### `../Debug-iphoneos/YogaKit/Yogakit.modulemap` not found
> [How to fix](https://github.com/facebook/react-native/issues/28503)
> > 1. open system preference
> > 2. open security & privacy
> > 3. click on full disk access
> > 4. click on the light yellow padlock in order to add xcode to the list
> > 5. click on + button to add new app and choose xcode
> > 6. dropdown will open then click on Applications
> > 7. Double click on Xcode
> > 8. click on yellow padlock to lock the folders back
> > 9. close xcode
> > 10. go to your project

### [FIRApp configure] error
> [How to fix](https://github.com/facebook/react-native/issues/28910)
> > Make sure adding `#import <Firebase.h>` above `#ifdef FB_SONARKIT_ENABLED`

### unable to find `main.jsbundle` file
> [How to fix](https://stackoverflow.com/questions/49505446/main-jsbundle-does-not-exist-this-must-be-a-bug-with-echo-react-native)
> > 1. Check if `ios/main.jsbundle` exists
> > 2. If it doesn't exist, run this command under `ios/`  
> > > `$react-native bundle --entry-file index.js --platform ios --dev false --bundle-output ios/main.jsbundle --assets-dest ios/assets`

### Building for iOS Simulator, but linking in object file built for iOS, for architecture 64 (ARM64) error
> [How to fix](https://stackoverflow.com/questions/63607158/xcode-12-building-for-ios-simulator-but-linking-in-object-file-built-for-ios)
> > 1. Go to `Build Setting`
> > 2. Go to `Architecture` > `Excluded Architecture`
> > 3. At `Debug` and `Release`, add `Any iOS Simulator SDK`
> > 4. Add the value next to 3. with `arm64`

### Library not found 
`ld: warning: directory not found for option '-L-L/Users/.../Library/Developer/Xcode/DeriveData/.../Build/Products/Release-iphonesimulator/...
ld: library not found for ...`
> [How to fix](https://github.com/facebook/react-native/issues/28483)
> > * On Xcode > File > Workspace Settings > Build System > "New Build System"