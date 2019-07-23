# Ultimate Control
The Ultimate control is a custom `ContentView` that has a grid containing a `FloatingLabel` and an `UltimateEntry`. The reason for this is so that we can have mock a floating entry (use the `IsFloating` property).

The Ultimate control has features like
* floating
* entry image buttons
* A Rounded entry option
* Error state
* pre defined entry types (Password & ClearContents)


### Bindable Properties
**Control**

`Text`
* string property to get/set text of entry
* default is `string.Empty`

`Placeholder`
* string property to get/set placeholder of entry
* default is `string.Empty`

`PlaceholderColor`
* Color property to define the entries placeholder color
* default is `Color.DimGray`

`TextColor`
* Color property to define the entries text color
* default is `Color.Black`

_floating properties_

`IsFloating`
* boolean property to determine if entry is floating
* default is `true`

`FloatingSpace`
* int property to determine the size of space above and below the title of entry
* default is `10`

`FloatingTextEase`
* Easing property to determine the ease of the floating title animation
* default is `Easing.Linear`

`FloatingPlaceholderFontSize`
* int property to define the font size of the Placeholder
* default is `18`

`FloatingPlaceholderLeftMargin`
* int property to define the Left Margin of the Placeholder
* default is `15`

`TitleFontSize`
* int property to define the font size of the Title
* default is `14`

`TitleLeftMargin`
* int property to define the Left Margin of the Title
* default is `15`

**Entry**
* ImageButton 
* ShowError 
* IsRoundedEntry 
* ThicknessPadding 
* ReturnButton 
* NextView 
* EntryIsFocused 
* UseKeyboardPlaceholder 
* ErrorColor 
* FocusedBorderColor 
* FocusedBackgroundColor 
* ImageSource 
* ErrorImageSource 
* HidePasswordImageSource 
* AlwaysShowImage
