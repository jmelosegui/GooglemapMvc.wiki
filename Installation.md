Inside Visual Studio create a new AspNet Mvc Application. Open the package manager console and install the Googlemap Mvc nuget package by typing the following command.

##### PM> Install-Package Jmelosegui.Mvc.Googlemap

Once you have it go to the Views->Home->Index.cshtml and include the following
```
<div class="row">
    <div class="col-md-12">
        @(Html.GoogleMap().Name("map"))
    </div>
</div>
```
and at the end of that page add the following
```
@section scripts
{
    @(Html.GoogleMap().ScriptRegistrar())
}
```
Now hit F5 and you should see the map rendering on the page


### Change Google API & Google Analytic Key

1. `_GoogleAnalytics.cshtml //contains the GA key`
2. Unsure where the googlemaps v3 API key is set // someone please update