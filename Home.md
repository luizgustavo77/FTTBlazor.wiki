## 💻 About
Our project aims to present Microsoft's solution for SPA and PWA applications called Blazor
In Addition, we have the proposal to speed up development in .NET environments by uniting the components developed by us using MaterialDesign as the main style sheet with the REST architecture pattern

## 🧩 **Install**
> Below is described the necessary steps to install the components
- nupkg
``` cmd
Install-Package FTTBlazor
Install-Package FTTBlazor.Common
```
- css
``` html
   <link rel="stylesheet" href="https://fonts.googleapis.com/icon?family=Material+Icons" />
   <link rel="stylesheet" href="https://unpkg.com/material-components-web@latest/dist/material-components-web.min.css" />
   <link rel="stylesheet" href="_content/FTTBlazor/fttBlazor.css" />
````
- startup
``` c#
builder.Services.AddScoped<FTTToastService>();
builder.Services.AddScoped(sp => new HttpClient { BaseAddress = new Uri(builder.HostEnvironment.BaseAddress) });
```
- imports
``` c#
@using FTTBlazor
```

## 💼 Undergraduate thesis advisor

Prof. Doutor Eduardo Savino Gomes

## 🙋🏻 Project developers

* Responsible for Angular.js development, 082170016


* Responsible for the scientific article, 082170024


* Responsible for project management and scientific article, 082170029


* Responsible for Blazor WebAsembly development, 082170039