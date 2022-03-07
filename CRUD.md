> Use the series of components described in a simple CRUD application communicating with an API Rest.

## Example
```c#
<FTTBlazor.Components.Crud.FTTCrud Interface="Common.PokeAPI.PokemonDTO" Columns="cols" Endpoint="@endpoint" Title="Pokemons">
            <ModalContent>
                <FTTInput Label="Nome" @bind-Value="@context.Name" Size="12"></FTTInput>
            </ModalContent>
</FTTBlazor.Components.Crud.FTTCrud>
```

## FTTCrud attributes

* ModalContent: Modal content

* Filter: Data filter

* OnBeforeAdd: Call event after creating an item

* OnAddClick: Call event before creating an item

* PageSize: Number of itens to show

* Endpoint: API endpoint

* Title: Modal title

* CanCreate: Permission to create an item

* CanDelete: Permission to delete an item

* CanEdit: Permission to update an item

* CanRead: Permission to view an item

* Columns: Columns to be displayed in the table

* Token: Token to use as a parameter in the request