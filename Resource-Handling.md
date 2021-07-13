Using [StartUrl](https://github.com/edgesharp/EdgeSharp/blob/ba6bb7f38880e34db392d5b7886eb1911d233a85/src/EdgeSharp.Core/Configuration/IConfiguration.cs#L18), resource files (html, css, javasctipt etc) can be loaded in 3 different ways:

- real website (e.g `https://bing.com`)
- full filepath (e.g `C:\app\index.html`)
- local resource (e.g `local://app/inAdex.html`)
- OWIN/ASP.NET Core resource (e.g `https://edgesharp.test/`)

For real websites and a full filepath, no configuration of resource handlers required. Local resources will require either [mapping a host to a folder](https://docs.microsoft.com/en-us/dotnet/api/microsoft.web.webview2.core.corewebview2.setvirtualhostnametofoldermapping?view=webview2-dotnet-1.0.864.35) or a [resource handler](https://github.com/edgesharp/EdgeSharp/blob/main/src/EdgeSharp.Core/Network/IResourceRequestSchemeHandler.cs). OWIN/ASP.NET Core resource handling will require an [OWIN Startup](https://github.com/edgesharp/EdgeSharp.Samples/blob/60a862ae703720b2ccfbe9f877276b2cb75252f4/win-32/EdgeSharp.Razor.Sample/SampleOwinApp.cs#L16).

- [Host To Folder Mapping](Host-To-Folder-Mapping)
- [Local and External Resource Mapping](Local-and-External-Resource-Mapping)
- [OWIN/ASP.NET Core](OWIN-ASP.NET-Core)
