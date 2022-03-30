> A popup dialog will open overlaying the page content when clicking the button. The dialog closes when clicking outside the popup

## ⚙️ Example

``` c#
<button type="button" class="ftt-blazor-button" @onclick="@(e => { dialogIsOpen = true; })">OPEN DIALOG</button>

<FTTDialog @bind-IsOpen="@dialogIsOpen">
    <FTTDialogTitle>
        DialogTitle region
    </FTTDialogTitle>
    <FTTDialogContent>
        <hr />
        DialogContent region
        <hr />
    </FTTDialogContent>
    <FTTDialogActions>
        DialogActions region
    </FTTDialogActions>
</FTTDialog>
```

## 📖 Dialog attribute

* bind-IsOpen: Is bool
``` c#
@code{
    bool dialogIsOpen { get; set; } = false;
}
```