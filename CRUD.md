> Use the series of components described in a simple CRUD application communicating with an API Rest.

## ⚙️ Example
```c#
@code {
#if DEBUG
    string endpoint = "https://localhost:44306/Pokemon";
#else
    string endpoint = "https://localhost:44306/Pokemon";
#endif

    public List<FTTBlazor.FTTGridColumn> cols = new List<FTTBlazor.FTTGridColumn>();

    protected override async Task OnParametersSetAsync()
    {
        cols.Add(new FTTBlazor.FTTGridColumn() { FieldName = "Id", FieldDescription = "Id" });
        cols.Add(new FTTBlazor.FTTGridColumn() { FieldName = "Name", FieldDescription = "Nome" });
    }
}

<FTTBlazor.Components.Crud.FTTCrud Interface="Common.PokeAPI.PokemonDTO" Columns="cols" Endpoint="@endpoint" Title="Pokemons">
            <ModalContent>
                <FTTInput Label="Nome" @bind-Value="@context.Name" Size="12"></FTTInput>
            </ModalContent>
</FTTBlazor.Components.Crud.FTTCrud>
```

## 🔨 FTTEntity
> The interface must implement FTTEntity object

``` c#
public class PokemonDTO : FTTEntity
{
}
```

## 🔧 Paggin on the server
> Apply the QueryString to capture the variables below

- pagesize: Number of itens to show
- currentpage: Current page

``` c#
[HttpGet]
public IEnumerable<PokemonDTO> Get([FromQuery] int pagesize = 50, [FromQuery] int currentpage = 0)
{
   return new PokemonService(_dbContext).GetAll(pagesize, currentpage);
}
```

## 📖 FTTCrud attributes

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