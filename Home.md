# **LeafletForBlazor NuGet package**

This package provides a .NET control with map functionality. This control allows adding a map in Blazor based applications.
The control is developed in C#, JavaScript.

[nuget.org](https://www.nuget.org/packages/LeafletForBlazor#readme-body-tab)

## Code example

### Blazor Page

    <RealTimeMap @ref = "realTimeMap" Parameters = "@parameters" height="620px" width="620px"></RealTimeMap>

### Code Block
'
    @code{
        RealTimeMap? realTimeMap;
        RealTimeMap.LoadParameters parameters = new RealTimeMap.LoadParameters()
            {
                location = new RealTimeMap.Location()
                {
                     latitude = 50.87690368156244,
                     longitude = 12.088728099814158
                },
                zoom_level = 6
            };
    }