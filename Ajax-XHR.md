IPC with WebView2 using [Ajax XHR](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/Using_XMLHttpRequest) is done with the standard Ajax XHR or any wrapper/implementer of XHR syntax like [jQuery.ajax()](https://api.jquery.com/jquery.ajax/), [fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API), [axios](https://github.com/axios/axios) or another XHR wrapper/implementer.
 
To setup for Ajax/XHR for a request "htttp://edgesharp.com/helloworld" will require:

Scheme: http <br />
Host: edgesharp.com <br />
Route Path: /helloworld

1. [Create & Register ActionController](#createRegisterActionController)
2. [Register Url Scheme](#regitserUrlScheme)
3. [Make The Request](#makeTheRequest)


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
 
<a name="regitserUrlScheme">
 
## Register Url Scheme

Developers can either use the [default url scheme](https://github.com/webview2/EdgeSharp/blob/ba6bb7f38880e34db392d5b7886eb1911d233a85/src/EdgeSharp.Core/Defaults/Configuration.cs#L50) - "http://edgesharp.com" or register a new one. If default is preferred, nothing needs to be done, all requests must just start with : "http://edgesharp.com" with request path appended e.g /helloworld.

To register a Ajax/XHR route to action Scheme, it requires
- Scheme - e.g http, https
- Host - e.g edgesharp.com, myhost.com - these are arbitrary/fake hostnames that are not expected to be real hostnames.
- Folder - null. It is redundant - unused
- Scheme type - RouteToAction. Other scheme types can be found at: [UrlSchemeType](https://github.com/edgesharp/EdgeSharp/blob/ba6bb7f38880e34db392d5b7886eb1911d233a85/src/EdgeSharp.Core/Infrastructure/UrlSchemeType.cs#L6).
 
Following will use:
Scheme| Host| Folder | Scheme Type
:-- | :-- | :--| :-- 
http| myhost.com | null| RouteToAction
 
 ````csharp
var config = new Configuration();
var actionScheme = new UrlScheme("http", "myhost.com", null, UrlSchemeType.RouteToAction);;
config.UrlSchemes.Add(actionScheme);

````

<a name="makeTheRequest">
 
## Make The Request

Using the default schecme ("http", "edgesharp.com") to call the action HelloWorld in HelloWorldActionController above.

````javascript
axios.get('http://edgesharp.com/helloworld')
.then(response => {
if (response.status == 200) {
   // response.data : "Hello, World!";
}
else {
	console.log(response);
}
})
.catch(error => {
	console.log(error)
});
````

Axios is used here as an example, but any Ajax/XHR library can be used.

See usage in [Win3](https://github.com/webview2/EdgeSharp.Samples/blob/60a862ae703720b2ccfbe9f877276b2cb75252f4/win-32/EdgeSharp.Sample/app/pages/movies.js#L31), [WinForms](https://github.com/webview2/EdgeSharp.Samples/blob/60a862ae703720b2ccfbe9f877276b2cb75252f4/winform/EdgeSharp.WinForms.Sample/app/pages/home.js#L14), [Wpf](https://github.com/webview2/EdgeSharp.Samples/blob/60a862ae703720b2ccfbe9f877276b2cb75252f4/wpf/EdgeSharp.Wpf.Sample/app/pages/movies.js#L31).