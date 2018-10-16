As you probably noticed already, we translate our style presets into modifiers.
**Modifiers** will help you create a stunning UI easily and quickly.

**[!IMPORTANT]** <br>
Make sure to use modifiers only on uilib components, some modifiers can cause issues on Android when used on React Native components.

### Align Faster
Use our alignment props to quickly position your content without getting confused calculating all these flex rules.
**left**, **top**, **right**, **bottom**, **row**, **center**, **centerH (Horizontal Center)**, **centerV (Vertical Center)**, **spread**

```
<View left>
  <Button label="Button">
</View>

<View right>
  <Button label="Button">
</View>

<View top>
  <Button label="Button">
</View>

<View bottom>
  <Button label="Button">
</View>

<View center>
  <Button label="Button">
</View>
```
<img src="https://cloud.githubusercontent.com/assets/1780255/24798566/4de91efc-1b9f-11e7-9974-e06e3daa7c63.png" width="160"/> <img src="https://cloud.githubusercontent.com/assets/1780255/24798569/50dc99a4-1b9f-11e7-8231-fbcbb139a010.png" width="160"/> <img src="https://cloud.githubusercontent.com/assets/1780255/24798571/52766d08-1b9f-11e7-95a3-b2b262e81170.png" width="160"/> <img src="https://cloud.githubusercontent.com/assets/1780255/24798572/545b7abe-1b9f-11e7-9098-409ceee6ff22.png" width="160"/> <img src="https://cloud.githubusercontent.com/assets/1780255/24798575/55e3c4f4-1b9f-11e7-998d-7986a038abb6.png" width="160"/>

### Spacing & Styling
Same goes here... space, stretch and color in a more readable way.

- **[colorKey]** (text color), **background-[colorKey]**
`<Text pink>...</Text>`
`<View bg-pink>...</View>`

- **[typographyPresetKey]** (text components)
`<Text h1>...</Text>`

- **flex**, **flex-[value]**
```jsx
<View flex> // be default is flex=1
  <View flex-2/>
  <View flex-3/>
  <View flex-4/>
</View>
```

- **padding-[value]**, **paddingL-[value]**, **paddingT-[value]**, **paddingR-[value]**, **paddingB-[value]**, **paddingH-[value]**, **paddingV-[value]**
`<View paddingV-20 paddingH-30>...</View>`

- **margin-[value]**, **marginL-[value]**, **marginT-[value]**, **marginR-[value]**, **marginB-[value]**, **marginH-[value]**, **marginV-[value]**
`<View marginT-5 marginB-10>...</View>`

* padding and margin modifiers can also take [Spacing](https://github.com/wix/react-native-ui-lib/blob/master/src/style/spacings.js) constants. `<View margin-s5 padding-s2>...</View>`

Check out [this example](https://github.com/wix/react-native-ui-lib#usage) where we use most of these props
