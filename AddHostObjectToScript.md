IPC with WebView2 using [AddHostObjectToScript](https://docs.microsoft.com/en-us/dotnet/api/microsoft.web.webview2.core.corewebview2.addhostobjecttoscript?view=webview2-dotnet-1.0.864.35) requires using the [default host object](https://github.com/webview2/EdgeSharp/blob/e5d743fd9b52ac94ad96c1fc6d1094b635569574/src/EdgeSharp.Core/Remote/RequestHandlerServer.cs#L13) or [creating & registering a custom host object](https://github.com/webview2/EdgeSharp/wiki/Creating-Registering-Host-Objects), registering relevant ActionController(s), using the [default scheme](https://github.com/webview2/EdgeSharp/blob/e5d743fd9b52ac94ad96c1fc6d1094b635569574/src/EdgeSharp.Core/Defaults/Configuration.cs#L50) or adding a new one.


1. [Create & Register Host Objects](#createRegisterHostObjects)
2. [Create & Register ActionController](#createRegisterActionController)
3. [Make The Request](#makeTheRequest)

<a name="createRegisterHostObjects">

## Create & Register Host Objects

In most cases, developers do not need to register new host object(s). They should just use the [default host object](https://github.com/webview2/EdgeSharp/blob/e5d743fd9b52ac94ad96c1fc6d1094b635569574/src/EdgeSharp.Core/Remote/RequestHandlerServer.cs#L13) which is [preregisted](https://github.com/webview2/EdgeSharp/blob/f4c7eafdb21f356169dec6e380459a66a2b56d2a/src/EdgeSharp/Browser/BrowserWindow.cs#L313) for them.

However, developers who want to create new host object(s) can do so using the guide- [here](https://github.com/webview2/EdgeSharp/wiki/Creating-Registering-Host-Objects) or other approaches outside EdgeSharp.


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
try {
    let remObject = await window.chrome.webview.hostObjects.execute;
    let result = await remObject.Send('/helloworld), null);
    // result : "Hello, World!";
} catch (err) {
console.error(error);
}

````


See usage in [Win3](https://github.com/webview2/EdgeSharp.Samples/blob/60a862ae703720b2ccfbe9f877276b2cb75252f4/win-32/EdgeSharp.Sample/app/pages/home.js#L30), [WinForms](https://github.com/webview2/EdgeSharp.Samples/blob/60a862ae703720b2ccfbe9f877276b2cb75252f4/winform/EdgeSharp.WinForms.Sample/app/pages/movies.js#L71), [Wpf](https://github.com/webview2/EdgeSharp.Samples/blob/60a862ae703720b2ccfbe9f877276b2cb75252f4/wpf/EdgeSharp.Wpf.Sample/app/pages/movies.js#L71)
 
 

 
 