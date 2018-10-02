
```jsx
import {TagsInput} from 'react-native-ui-lib';

<TagsInput
  containerStyle={{marginBottom: 20}}
  placeholder="Enter Tags"
  tags={this.state.tags} // array of strings/objects
  onChangeTags={(tags) => this.setState({tags})}
  getLabel={(tag) => tag.label}
  inputStyle={{fontSize: 22, color: 'blue'}}
  renderTag={(tag, index, shouldMarkTagToRemove) => <View>...</View>}
  hideUnderline={true/false}
/>
```

![Tags Input](https://media.giphy.com/media/3oEhn7JyhT1VfXticE/giphy.gif)

Since Android does not support TextInput _onKeyPress_ callback, the feature that removes tags on Backspace won't work.
In Order to fix it, follow these instructions:

Update your dependencies in `android/app/build.gradle`:

```gradle
dependencies {
  // Add this dependency:
  compile project(":react-native-ui-lib")
}
```

Update your `android/settings.gradle`:

```gradle
include ':react-native-ui-lib'
project(':react-native-ui-lib').projectDir = new File(rootProject.projectDir, '../node_modules/react-native-ui-lib/lib/android')
```

In your `MainApplication.java`, add to the `getPackages()` list:

```java
import com.wix.reactnativeuilib.textinput.TextInputDelKeyHandlerPackage;

@Override
protected List<ReactPackage> getPackages() {
  return Arrays.<ReactPackage>asList(
      // Add this package:
      new TextInputDelKeyHandlerPackage()
    );
}
```