Expectedly most developers would use [Host To Folder Mapping](https://github.com/edgesharp/EdgeSharp/wiki/Host-To-Folder-Mapping) to map local resources, but in rare situations this pre-built functionality may not be enough. For those kinds of situations, EdgeSharp allows registering resource handlers. The handlers can be used for local resources mapping (local to the the OS or within the same same OS network) and external resources e.g contained within an assembly. 

A resource handler must implement [IResourceRequestSchemeHandler](https://github.com/edgesharp/EdgeSharp/blob/main/src/EdgeSharp.Core/Network/IResourceRequestSchemeHandler.cs) and [registered](https://github.com/edgesharp/EdgeSharp/blob/f4c7eafdb21f356169dec6e380459a66a2b56d2a/src/EdgeSharp.Core/CoreServicesBase.cs#L35).

To register a resource handler, the devloper can either use the [default handler](https://github.com/edgesharp/EdgeSharp/blob/main/src/EdgeSharp.Core/Defaults/ResourceRequestSchemeHandler.cs) or create a custom one.

- [Using Default Handler](#defaultHandler)
- [Using Custom Handler](#customHandler)


<a name="defaultHandler">

## Using Default Handler

To use the [default handler](https://github.com/edgesharp/EdgeSharp/blob/main/src/EdgeSharp.Core/Defaults/ResourceRequestSchemeHandler.cs), no custom scheme needs registered, but the scheme and associated host must be registered/added in [UrlSchemes](https://github.com/edgesharp/EdgeSharp/blob/ba6bb7f38880e34db392d5b7886eb1911d233a85/src/EdgeSharp.Core/Defaults/Configuration.cs#L54)
 
 To register a resource Scheme, it requires
- Scheme - e.g http, https
- Host - e.g app, myFolder - relative to the application folder (where the exe is).
- Folder - null. It is redundant - unused
- Scheme type - ResourceRequest. Other scheme types can be found at: [UrlSchemeType](https://github.com/edgesharp/EdgeSharp/blob/ba6bb7f38880e34db392d5b7886eb1911d233a85/src/EdgeSharp.Core/Infrastructure/UrlSchemeType.cs#L6).

Following will use:
Scheme| Host| Folder | Scheme Type| Index or Default File
:-- | :-- | :--| :-- | :--
http| app| null| ResourceRequest| index.html

````csharp
var config = new Configuration();
var localResource = new UrlScheme("http", "app", null, UrlSchemeType.ResourceRequest);
config.UrlSchemes.Add(localResource);
config.StartUrl = "http://app/index.html";

````
<a name="customHandler">

## Using Custom Handler

The [default handler](https://github.com/edgesharp/EdgeSharp/blob/main/src/EdgeSharp.Core/Defaults/ResourceRequestSchemeHandler.cs) is suitable for local folders relative to the excutable location, for other sitautions like mapping networked folders, or resources in an assembly files (.dll), it is advisable to use a custom resource handler.

- 1. Create the custom resource scheme handler
````csharp
public class CustomResourceSchemeHandler : IResourceRequestSchemeHandler
{
    public UrlScheme UrlScheme 
    { 
	get { return new UrlScheme("http", "customFolder", null, UrlSchemeType.ResourceRequest); }
    }
	
    public virtual void ProcessRequest(IRequest request, CoreWebView2Deferral deferral, Action<IResponse, CoreWebView2Deferral> 
    callback)
     {
		---
     }
}
````
- 2. Register the custom resource handler
````csharp
class SampleSharpApp : EdgeSharpBasicApp
{
    public override void ConfigureServices(IServiceCollection services)
    {
        base.ConfigureServices(services);
	services.TryAddSingleton<IResourceRequestSchemeHandler, CustomResourceSchemeHandler>();
        // other service configuration can be placed here
    }
}
````