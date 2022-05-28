> LINK component

## ⚙️ Example

``` c#
<FTTLink BorderRight="true" Size="4" T="FTTBlazor.Common.AlunoAPI.AlunoDTO" Icon="visibility"
             Title="Aluno link" LabelLink="@aluno.Name">
        <Body>
            <FTTBlazor.Models.LinkPage Item="aluno"></FTTBlazor.Models.LinkPage>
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