# Elements
- [Screen](#screen "Screen Documentation")
- [Panel](#panel "Panel Documentation")
- [Button](#button "Button Documentation")
- [Toggle Button](#toggle-button "Toggle Button Documentation")


---


## Panel

The **Panel** is a **Container Element**. This means that it has the ability to contain other elements and has an opening and closening tag.


### Supported Properties
- [Spacing](./Spacing)
- [Clearance](./Clearance)
- [Color](./Color)
- [Overflow](./Overflow)
- [Display-Animation](./Display-Animation)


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
- [Spacing](./Spacing)
- [Color](./Color)
- [Font-Color](./Font-Color)
- [Font-Size](./Font-Size)
- [Click](./Click)
- [Hover](./Hover)
- [Display-Animation](./Display-Animation)
- [Hover-Animation](./Hover-Animation)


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
- [Spacing](./Spacing)
- [Color](./Color)
- [Active-Color](./Active-Color)
- [Font-Color](./Font-Color)
- [Font-Size](./Font-Size)
- [Click](./Click)
- [Hover](./Hover)
- [Display-Animation](./Display-Animation)
- [Hover-Animation](./Hover-Animation)


### Planed Properties
- Sound related properties


### Example
```xml
<toggle-button spacing="10p" color="button-color" active-color="color-if-toggled" font-size="50p" click="event-name" display-animation="cool-slide-animation">
```