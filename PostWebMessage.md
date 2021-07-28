IPC with WebView2 using [PostWebMessage](https://docs.microsoft.com/en-us/dotnet/api/microsoft.web.webview2.core.corewebview2.postwebmessageasjson?view=webview2-dotnet-1.0.864.35) requires a [default JavaScript promise](https://github.com/webview2/EdgeSharp/blob/main/src/EdgeSharp.Core/postMessagePromise.js) or similar, registering relevant ActionController(s), using the [default scheme](https://github.com/webview2/EdgeSharp/blob/e5d743fd9b52ac94ad96c1fc6d1094b635569574/src/EdgeSharp.Core/Defaults/Configuration.cs#L50) or adding a new one.


1. [PostWebMessage Promise](#postWebMessagePromise)
2. [Create & Register ActionController](#createRegisterActionController)
3. [Make The Request](#makeTheRequest)

<a name="postWebMessagePromise">

## PostWebMessage Promise

EdgeSharp provides a [default JavaScript promise](https://github.com/webview2/EdgeSharp/blob/main/src/EdgeSharp.Core/postMessagePromise.js). This is a wrapper on "window.chrome.webview.postMessage". The promise is loaded on [DOM Document Load event](https://github.com/webview2/EdgeSharp/blob/f4c7eafdb21f356169dec6e380459a66a2b56d2a/src/EdgeSharp.Core/Defaults/ResourceRequestHandler.cs#L422) using CoreWeb2 API [AddScriptToExecuteOnDocumentCreatedAsync](https://docs.microsoft.com/en-us/dotnet/api/microsoft.web.webview2.core.corewebview2.addscripttoexecuteondocumentcreatedasync?view=webview2-dotnet-1.0.864.35).

If the promise is loaded successfully, there is nothing left for the developer to do, just use as-is. If the promise is not successfully loaded, either due to iframe or other reasons, the developer can use the [promise file](https://github.com/webview2/EdgeSharp/blob/main/src/EdgeSharp.Core/postMessagePromise.js) as an external JavaScript file in their html documents:

Like

````javascript
   <head>
      ----
      <script src = "postMessagePromise.js" type = "text/javascript"/></script>
   </head>
````

<a name="createRegisterActionController">

## Create & Register ActionController

Every request is mapped to an Action (method) defined in an ActionController class. 
A sample action will be (HelloWorld):

````csharp
[ActionController(Name = "HelloWorldActionController", Description = "HelloWorld controller")]
public class HelloWorldActionController : ActionController
{
	[ActionRoute(Path = "/helloworld")]
	public string HelloWorld()
	{
		return "Hello, World!";
	}
}
````
 
Next, the ActionController class "HelloWorldActionController" will be registered in the Application 'ConfigureServices" method either by registering the ActionController itself or the Assembly that contains the controller.

Registering the ActionController:
````csharp
public class HelloWorldApp : EdgeSharpApp
{
	public override void ConfigureServices(IServiceCollection services)
	{
		base.ConfigureServices(services);
		// other service configuration can be placed here
		
		services.AddSingleton<ActionController, HelloWorldActionController>();
	}
}
````

Registering the ActionController assembly:
````csharp
public class HelloWorldApp : EdgeSharpApp
{
	public override void ConfigureServices(IServiceCollection services)
	{
		base.ConfigureServices(services);
		// other service configuration can be placed here

		RegisterActionControllerAssembly(services, typeof(HelloWorldActionController).Assembly);
	}
}
````
 
<a name="makeTheRequest">
 
## Make The Request

Using the path /helloworld to call the action HelloWorld in HelloWorldActionController above.

````javascript
window.external.Execute('/helloworld' )
	.then(function (response) {
		// response : "Hello, World!";
	})
	.catch(function (error) {
		console.error(error);
	});

````


See usage in [Win3](https://github.com/webview2/EdgeSharp.Samples/blob/60a862ae703720b2ccfbe9f877276b2cb75252f4/win-32/EdgeSharp.Sample/app/pages/home.js#L2), [WinForms](https://github.com/webview2/EdgeSharp.Samples/blob/60a862ae703720b2ccfbe9f877276b2cb75252f4/winform/EdgeSharp.WinForms.Sample/app/pages/movies.js#L4), [Wpf](https://github.com/webview2/EdgeSharp.Samples/blob/60a862ae703720b2ccfbe9f877276b2cb75252f4/wpf/EdgeSharp.Wpf.Sample/app/pages/home.js#L2)
