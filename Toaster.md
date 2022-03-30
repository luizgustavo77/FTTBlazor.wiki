> When clicking on any of the buttons below, a notification will open overlaying the page content

## 🔧 Inject
``` c#
@inject FTTToastService toastService
```

## ⚙️ Example
``` c#
<button class="ftt-blazor-button" @onclick="@(() => toastService.ShowToast("INFO message", FTTToastEnum.Info))">
            INFORMATION
</button>
```

## 📖 ShowToastParameters

* **Message:** Message that will be displayed when loading the Toast component

* **ToastEnum:** Notification type. The accepted notification types are:
   * Info
   * Success
   * Warning
   * Error