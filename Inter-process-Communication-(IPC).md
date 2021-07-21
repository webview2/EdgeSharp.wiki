EdgeSharp offers 3 primary IPC processes to communicate between the WebView2 renderer process (HTML, JavaScript frontend) and the WebView2 browser process (C#) - [AddHostObjectToScript](https://docs.microsoft.com/en-us/dotnet/api/microsoft.web.webview2.core.corewebview2.addhostobjecttoscript?view=webview2-dotnet-1.0.864.35) , [PostWebMessage](https://docs.microsoft.com/en-us/dotnet/api/microsoft.web.webview2.core.corewebview2.postwebmessageasjson?view=webview2-dotnet-1.0.864.35) and [Ajax XHR](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/Using_XMLHttpRequest). 

[OWIN ASP.NET Core](https://github.com/webview2/EdgeSharp/wiki/OWIN-ASP.NET-Core) can be considered the fourth, but this is more an extension to EdgeSharp.

All IPC process requires creating and registering related [ActionController](https://github.com/webview2/EdgeSharp.Samples/blob/60a862ae703720b2ccfbe9f877276b2cb75252f4/win-32/EdgeSharp.Shared/ActionControllers/HomeActionController.cs#L10) class(es) to processs requests sent to the C# browser (backend). See - [Action Controllers](Action-Controllers) for more info.

* [AddHostObjectToScript](AddHostObjectToScript)
* [PostWebMessage](PostWebMessage)
* [Ajax XHR](Ajax-XHR)
* [ActionControllers](ActionControllers)
* [Creating & Registering Host Objects](Creating-Registering-Host-Objects)
* [Creating & Registering Script Executors](Creating-Registering-Script-Executors)
* [Registering Custom Request Scheme Handlers](Registering-Custom-Request-Scheme-Handlers)
