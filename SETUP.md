## Install uilib
run `npm install --save react-native-ui-lib`

## Demo App
Our demo app is located [here](https://github.com/wix/react-native-ui-lib/tree/master/demo). 

To run it:
- install dependencies: `npm install`
- start the packager: `npm start` 
- run: `react-native run-ios` or `react-native run-android` (or within Xcode or Android Studio)

## Install uilib Native Components
1. `react-native link react-native-ui-lib`. Will link the iOS library.
2. Manual linking: 
	iOS
	1. In Xcode, in Project Navigator (left pane), right-click on the Libraries > Add files to [project name]. Add `node_modules/react-native-ui-lib/lib/ios/reactnativeuilib.xcodeproj`. 
    2. In Xcode, in Project Navigator (left pane), click on your project (top), then click on your target row (on the "project and targets list", which is on the left column of the right pane) and select the Build Phases tab (right pane). In the Link Binary With Libraries section add `libreactnativeuillib.a`. 

	Android
	1. In `android/app/build.gradle`:
		```
			dependencies {
				implementation project(':react-native-ui-lib')
			}
		```
	2. In `android/settings.gradle`:
		```
			include ':react-native-ui-lib'
			project(':react-native-ui-lib').projectDir = new File(rootProject.projectDir, '../node_modules/react-native-ui-lib/lib/android')
		```
	3. In `MainApplication.java`: (choose the native component you want to use)
		```
			import com.wix.reactnativeuilib.highlighterview.HighlighterViewPackage;
			import com.wix.reactnativeuilib.textinput.TextInputDelKeyHandlerPackage;
			import com.wix.reactnativeuilib.wheelpicker.WheelPickerPackage;

			…
			@Nullable
   			@Override
    			public List<ReactPackage> createAdditionalReactPackages() {
        			return Arrays.asList(
                			new HighlighterViewPackage(),
                			new TextInputDelKeyHandlerPackage(),
                			new WheelPickerPackage()
        			);
    			}
		```

## Native Dependencies
Some of the components are using these native dependencies, they are defined as peer dependencies so can install the version that suit you. 

* "react-native-gesture-handler": ">=1.5.0",
* "react-native-reanimated": ">=1.4.0",
* "@react-native-community/blur": ">=3.4.1",
* "react-native-interactable": ">=2.0.0"
