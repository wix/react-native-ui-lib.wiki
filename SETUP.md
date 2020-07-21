## Install uilib
First, run `npm install react-native-ui-lib`

And then, install **peer dependencies** 
```
npm i react-native-gesture-handler react-native-reanimated @react-native-community/blur @react-native-community/datetimepicker @react-native-community/netinfo @react-native-community/picker

cd ios && pod install
```

## Install Native Dependencies (must)
Some of the components are using these native dependencies, they are defined as peer dependencies so you can install the version that suit you. 

* "react-native-gesture-handler": ">=1.5.0",
* "react-native-reanimated": ">=1.4.0",
* "@react-native-community/blur": ">=3.4.1",
* ~~"react-native-interactable": ">=2.0.0"~~ (No Need in >=V5.0.0)
* "@react-native-community/datetimepicker": "^2.1.0"
* "@react-native-community/netinfo": "^5.6.2"
* "@react-native-community/picker": "^1.6.5"


## Running Demo App

- Clone our repo
- Install dependencies: `npm install`
- Pod install: `cd ios && pod install`
- Start the packager: `npm start` (from the root folder) 
- Build the app: `react-native run-ios` or `react-native run-android` (or within Xcode or Android Studio)
