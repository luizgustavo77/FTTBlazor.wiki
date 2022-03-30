> Divide model

## ⚙️ Example
``` C#
<FTTGridDivider Iscollapsible="true" FTTFields="true" IsCollapsed="true" Title="Divider" AddButtonIsVisible="true">
        <FTTInput BorderRight="true" Size="4" Label="Input" @bind-Value="Texto"></FTTInput>
        <FTTInput Type="InputType.Color" BorderRight="true" Size="4" Label="Color" @bind-Value="Color"></FTTInput>
        <FTTInput Type="InputType.Time" BorderRight="true" Size="4" Label="Time" @bind-Value="Time"></FTTInput>
</FTTGridDivider>
```

## 📖 FTTGridDivider attributes

* AddButtonIsVisible: Enable button to add an item (customizable callback event)

* Title: Header text

* AddButtonOnClick: Add button callback event to add an item

* Iscollapsible: Determines whether or not content visibility is optional

* IsCollapsed: Determines default visibility of the content

* FTTFields: Determines if there is data input to enable the grid