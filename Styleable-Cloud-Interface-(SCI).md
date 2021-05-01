# Elements

- [Screen](#screen)
- [Panel](#panel)
- [Button](#button)
- [Toggle Button](#toggle-button)


---


## Panel

The **Panel** is a **Container Element**. This means that it has the ability to contain other elements and has an opening and closening tag.


### Supported Properties
- [Spacing](#spacing)
- [Clearance](#clearance)
- [Color](#color)
- [Overflow](#overflow)
- [Display-Animation](#display-Animation)


### Example
```xml
<panel spacing="10%" clearance="10p 20p" color="background-color" overflow="scroll">
  <button spacing="10p" color="button-color" font-size="50p" click="event-name" display-animation="cool-slide-animation">
</panel>
```


---


## Button

The **Button** is not a **Container Element**. It can only have a text element as a child.


### Supported Properties
- [Spacing](#spacing)
- [Color](#color)
- [Click](#click)
- [Hover](#hover)
- [Display-Animation](#display-Animation)
- [Hover-Animation](#hover-Animation)


### Planed Properties
- Sound related properties


### Example
```xml
<button spacing="10p" color="button-color" font-size="50p" click="event-name" display-animation="cool-slide-animation">
```


---


## Toggle-Button

The **Toggle-Button** is not a **Container Element**. It can't contain any child elements.


### Supported Properties
- [Spacing](#spacing)
- [Color](#color)
- [Active-Color](#active-Color)
- [Click](#click)
- [Hover](#hover)
- [Display-Animation](#display-Animation)
- [Hover-Animation](#hover-Animation)


### Planed Properties
- Sound related properties


### Example
```xml
<toggle-button spacing="10p" color="button-color" active-color="color-if-toggled" font-size="50p" click="event-name" display-animation="cool-slide-animation">
```


# Properties

Properties are constraints, that the element has to follow. Properties have a key, and a corresponding value. Values can be **Strings**, **Numbers** or **Booleans**. Numerical values can use the `%` extension to declare a percentage of the parents working area, `p` to show that it is a question of pixels, `a` to declare a value in proportion to its corresponding opposite (e.g. if you specify a width value with a the final width value would be the height value times your specified value) or if you want to use a percentage of the whole screen, you use `r` as the extension. If multiple values are present, then they are seprarated by spaces, **not by commas**. Some properties are necessary for an element to get properly displayed.

- [Spacing](#spacing)
- [Clearance](#clearance)
- [Color](#color)
- [Active-Color](#active-Color)
- [Font-Color](#font-color)
- [Font-Size](#font-size)
- [Placeholder](#placeholder)
- [Overflow](#overflow)
- [Click](#click)
- [Hover](#hover)
- [Display-Animation](#display-Animation)
- [Hover-Animation](#hover-Animation)


## Spacing

The Spacing property defines the minimal distance between the element and it's parents working area. It accepts 4 values for left, top, right, bottom or 2 values for left-right and top-bottom or 1 value for all four sides. The value can be any numerical value described in [the documentation of properties](#properties) or `max` what stands for the maximal distance to an edge of the working area.

### Example
```xml
<panel ... spacing="532p 0.3a " ...>
  ...
</panel>

or

<panel ... color="background" ...>
  ...
</panel>
```


## Clearance

The Clearance property defines the distance between the element and it's corresponding working area (the area where child elements can be placed in).


## Color

The Color Property defines the background color of the element. It accepts RGB Colors, RGBA Colors or a reference to a color stored in the SCI's Color Set.

### Example
```xml
<panel ... color="0.3 0.4, 0.2" ...>
  ...
</panel>

or

<panel ... color="background" ...>
  ...
</panel>
```
