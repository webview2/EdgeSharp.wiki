[Host-To-Folder](https://docs.microsoft.com/en-us/dotnet/api/microsoft.web.webview2.core.corewebview2.setvirtualhostnametofoldermapping?view=webview2-dotnet-1.0.864.35) mapping is the primary way to load resource files for EdgeSharp as it requires no custom resource handler. All is required is to add/register it in the [Schemes](https://github.com/edgesharp/EdgeSharp/blob/ba6bb7f38880e34db392d5b7886eb1911d233a85/src/EdgeSharp.Core/Configuration/IConfiguration.cs#L42).

To register Host-To-Folder Scheme, it requires
- Scheme - e.g http, https
- Host - e.g edgesharp.com, myhost.com
- Folder - The folder name - usually relative to the application folder (where the exe is).
- Scheme type - HostToFolder. Other scheme types can be found at: [UrlSchemeType](https://github.com/edgesharp/EdgeSharp/blob/ba6bb7f38880e34db392d5b7886eb1911d233a85/src/EdgeSharp.Core/Infrastructure/UrlSchemeType.cs#L6).

Following will use:
Scheme| Host| Folder | Scheme Type| Index or Default File
:-- | :-- | :--| :-- | :--
http| app| app| HostToFolder| index.html

````csharp
var config = new Configuration();
var hostToFolderscheme = new UrlScheme("http", "app", "app", UrlSchemeType.HostToFolder);
config.UrlSchemes.Add(hostToFolderscheme);
config.StartUrl = "http://app/index.html";
````