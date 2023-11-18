# SkeletonEffect Class

`SkeletonEffect` provides attached properties for creating skeleton loading effects on views.

## Public Properties

### IsParent
- Type: `bool`
- Description: Gets or sets a value indicating whether the associated view is considered a parent for the skeleton effect.

### IsBusy
- Type: `bool`
- Description: Gets or sets a value indicating whether the associated view is busy (loading) and should display the skeleton effect.

### Hide
- Type: `bool`
- Description: Gets or sets a value indicating whether the associated view should be hidden during the skeleton effect.

### BackgroundColor
- Type: `Color`
- Description: Gets or sets the background color for the skeleton effect.

### Animation
- Type: `BaseAnimation`
- Description: Gets or sets the animation used for the skeleton effect.
- Possible values: None, Fade, Beat, HorizontalShake, VerticalShake and custom animation inheriting from BaseAnimation.

#### AnimationInterval
- Type: `Int`
- Description: Animation interval when is busy.
- Value in milliseconds.
- The default value is 500.

#### AnimationParameter 
- Type: double?
- Animation parameter to modify the animation.
- The default value is null.

