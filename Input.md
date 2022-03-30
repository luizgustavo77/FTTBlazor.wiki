# 🟣 Input (string)
> INPUT component

## ⚙️ Example
``` c#
<FTTInput BorderRight="true" Size="4" Label="Input" @bind-Value="Texto"></FTTInput>
```

## 📖 FTTInput attributes

* IsReadOnly: Boolean value that makes the element not mutable (the user can not edit it)

* Label: Label text

* bind-Value: Binds a value to a variable

* ValueChanged: Method callback when value has changed

* OnFocusOut: Callback method can be added to the FocusOut attribute

* OnInput: Callback method can be added to the OnInput attribute

* Size: Sets the element size

* Pattern: Validation pattern for input content

* Required: Determines whether filling in the field is mandatory or not

* BorderRight: Adds a border on the right

* Type: Determines the input type

* Icon: An ICON can be added at the end of the input

* IconClick: Callback method can be added to the icon IconClick attribute

* CssClass: Add a set of styles to the component

# 🟣 Input (int)
>

## ⚙️ Example
``` c#
<FTTNumber BorderRight="true" Size="4" Label="Input" @bind-Value="Number"></FTTNumber>
```

## 📖 FTTNumber attributes

* IsReadOnly: Boolean value that makes the element not mutable (the user can not edit it)

* Label: Label text

* bind-Value: Binds a value to a variable

* ValueChanged: Method callback when value has changed

* OnFocusOut: Callback method can be added to the FocusOut attribute

* OnInput: Callback method can be added to the OnInput attribute

* Size: Sets the element size

* Pattern: Validation pattern for input content

* Required: Determines whether filling in the field is mandatory or not

* BorderRight: Adds a border on the right

* Icon: An ICON can be added at the end of the input

* IconClick: Callback method can be added to the icon IconClick attribute

* CssClass: Add a set of styles to the component

# 🟣 Input Calendar (DateTime)
> INPUT component

## ⚙️ Example
``` c#
<FTTCalendar BorderRight="true" Size="4" Label="Check" @bind-Value="date"></FTTCalendar>
```

## 📖 FTTCalendar attributes

* IsReadOnly: Boolean value that makes the element not mutable (the user can not edit it)

* Label: Label text

* bind-Value: Binds a value to a variable

* ValueChanged: Method callback when value has changed

* Required: Determines whether filling in the field is mandatory or not

* Size: Sets the element size

* BorderRight: Adds a border on the right

* Pattern: Validation pattern for input content

# 🟣 Input Checkbox (bool)
> INPUT component

## ⚙️ Example
``` c#
<FTTCheckbox BorderRight="true" Size="4" Label="Check" @bind-Value="check"></FTTCheckbox>
```

## 📖 FTTCheckbox attributes

* IsReadOnly: Boolean value that makes the element not mutable (the user can not edit it)

* Label: Label text

* bind-Value: Binds a value to a variable

* ValueChanged: Method callback when value has changed

* OnValueChanged: Callback method can be added to the OnValueChanged attribute

* Size: Sets the element size

* Pattern: Validation pattern for input content

* Required: Determines whether filling in the field is mandatory or not

* BorderRight: Binds a value to a variable
