# 🟣 Select Enum
> Select with ENUM

## ⚙️ Example
``` c#
<FTTSelectEnums OnItemSelected="@(e => { Console.WriteLine("Selected: " + enumValue.ToString()); })"
                    BorderRight="true"
                    @bind-Value="@enumValue"
                    T="EnumPokemons"
                    Size="4"
                    Required="true"
                    Label="Enum example">
</FTTSelectEnums>
```

## 📖 FTTSelectEnums attributes

* **OnItemSelected:** Allows calling a method when switching items

* **BorderRight:** Adds a border on the right

* **bind-Value:** Binds a value to a variable that can be used in the "OnItemSelected" call

* **T:** Enum that will assemble the DDL (Data Definition Language)

* **Size:** Sets the element size

* **Required:** Boolean attribute that specifies that the field must be filled out before submitting the form

* **Label:** Label text

* **IsReadOnly:** Boolean value that makes the element not mutable (the user can not edit it)

# 🟣 Select String Array
> Select Array element using string object.

## ⚙️ Example
``` c#
<FTTSelectArray OnItemSelected="@(e => { Console.WriteLine("Selecionou: " + stringValue); })"
                    BorderRight="true"
                    @bind-Value="@stringValue"
                    Data="@ListPokemons"
                    Size="4"
                    Required="true"
                    Label="Sstring array example">
</FTTSelectArray>
```

## 📖 FTTSelectEnums attributes

* **OnItemSelected:** Allows calling a method when switching items

* **BorderRight:** Adds a border on the right

* **bind-Value:** Binds a value to a variable that can be used in the "OnItemSelected" call

* **Data:** Defines the name of the variable that will assemble the DDL (Data Definition Language)

* **Size:** Sets the element size

* **Required:** Boolean attribute that specifies that the field must be filled out before submitting the form

* **Label:** Label text

* **IsReadOnly:** Boolean value that makes the element not mutable (the user can not edit it)

# 🟣 Select Endpoint
> Select with Endpoint

## ⚙️ Example
``` c#
<FTTSelect OnItemSelected="@(e => { Console.WriteLine("Selecionou: ID " + Id + "NAME " + Name); })"
               BorderRight="true"
               T="Common.PokeAPI.PokemonDTO"
               Size="4"
               DataSourceEndpoint="@endpoint"
               Required="true"
               DataSourceDescField="Name"
               @bind-DataId="@Id"
               @bind-DataDesc="@Name"
               Label="String endpoint example"
               Filter="(x => !string.IsNullOrWhiteSpace(x.Name))">
</FTTSelect>
```

## 📖 FTTSelectEnums attributes

* **OnItemSelected:** Allows calling a method when switching items

* BorderRight:** Adds a border on the right

* **T:** Entity that will assemble the DDL (Data Definition Language)

* **Size:** Sets the element size

* **DataSourceEndpoint:** Endpoint to make a GET request

* **Required:** Boolean attribute that specifies that the field must be filled out before submitting the form

* **DataSourceDescField:** Defines the name of the bariable that will show in the DDL

* **bind-DataId:** Binds the id veriable to the component

* **bind-DataDesc:** Binds the descriptions variable to the component

* **Label:** Label text

* **Data:** Defines the name of the variable that will assemble the DDL (Data Definition Language)

* **IsReadOnly:** Boolean value that makes the element not mutable (the user can not edit it)

* **TokenProvider:** Adds a JWT to the request

* **Filter:** Specifies a filter to return those elements for which the expression is true
