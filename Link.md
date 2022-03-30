> LINK component

## ⚙️ Example

``` c#
<FTTLink BorderRight="true" Size="4" T="FTTBlazor.Common.PokeAPI.PokemonDTO" Icon="visibility"
             Title="Pokemon link" LabelLink="@pokemon.Name">
        <Body>
            <FTTBlazor.Models.LinkPage Item="pokemon"></FTTBlazor.Models.LinkPage>
        </Body>
        <Footer>
        </Footer>
</FTTLink>
```

## 📖 FTTLink attributes

* Body: Add modal content

* RenderFragment: Add modal footer content

* Title: Set modal title and LINK label

* LabelLink: Set the link name

* Size: Component size in view page

* Icon: LINK icon

* BorderRight: Binds a value to a variable