EdgeSharp implement's OWIN based [Chromium.AspNetCore.Bridge](https://github.com/amaitland/Chromium.AspNetCore.Bridge) which allows developers to integrate ASP.NET Core MVC, Razor and RazorPages without having to make network requests. Although this is primarily based on ASP.NET Core, with some tweaks developers can extend it for other OWIN based framework like [NancyFx](https://github.com/NancyFx/Nancy), [Carter](https://github.com/CarterCommunity/Carter) or a custom OWIN implementation.

[EdgeSharp.Core.Owin](https://github.com/edgesharp/EdgeSharp/tree/main/src/EdgeSharp.Core.Owin) contains all functionalities related to EdgeSharp OWIN. What developers need to be aware of that EdgeSharp OWIN applications requires an implementation of [OwinAppBuilder](https://github.com/edgesharp/EdgeSharp/blob/main/src/EdgeSharp.Core.Owin/OwinAppBuilder.Win32.cs) for Win32 or [OwinAppBuilder](https://github.com/edgesharp/EdgeSharp/blob/main/src/EdgeSharp.Core.Owin/OwinAppBuilder.cs) for WinForm/Wpf; setting the Scheme handler to use and setting apppropriate StartUrl.

- [Owin AppBuilder for Win32](#builderWin3)
- [Owin AppBuilder for WinForm/WPF](#builderWinFormWpf)
- [Register Owin Scheme](#registerOwinScheme)

<a name="builderWin3">

## Owin AppBuilder for Win32

Please see - [Sample Owin AppBuilder for Win32](https://github.com/edgesharp/EdgeSharp.Samples/blob/60a862ae703720b2ccfbe9f877276b2cb75252f4/win-32/EdgeSharp.Razor.Sample/SampleOwinApp.cs#L16) 
 
````csharp
public class SampleOwinApp : OwinAppStartup
{
   public SampleOwinApp()
	: base (new CoreServices())
   {
   }
	
   public override void ConfigureServices(IServiceCollection services)
   {
	 base.ConfigureServices(services);
	 --- configure services
  }
}
````
 
 The only requirement here is the CoreServices. Each of EdgeSharp hosts - Win32, WinForm and Wpf has its core services - [Win32 Core Services](https://github.com/edgesharp/EdgeSharp/blob/main/src/EdgeSharp/CoreServices.cs), [WinForm Core Services](https://github.com/edgesharp/EdgeSharp/blob/main/src/EdgeSharp.WinForms/CoreServices.cs) and [Wpf Core Services](https://github.com/edgesharp/EdgeSharp/blob/main/src/EdgeSharp.Wpf/CoreServices.cs). Although, the individual CoreServices class could be extended by inheritance, it is a lot easier to just override services in [ConfigureServices](https://github.com/edgesharp/EdgeSharp.Samples/blob/60a862ae703720b2ccfbe9f877276b2cb75252f4/win-32/EdgeSharp.Razor.Sample/SampleOwinApp.cs#L23) method.
 
 <a name="builderWinFormWpf">

## Owin AppBuilder for WinForm/WPF

WinForm and Wpf uses a common [AppBuilder](https://github.com/edgesharp/EdgeSharp/blob/main/src/EdgeSharp.Core/AppBuilder.cs) that requires an implementation of [IStartup](https://github.com/edgesharp/EdgeSharp/blob/main/src/EdgeSharp.Core/IStartup.cs) template parameter. Samples IStartup for WinForm/WPF can be found at [Sample WinForm IStartup](https://github.com/edgesharp/EdgeSharp.Samples/blob/main/winform/EdgeSharp.WinForms.Razor.Sample/Startup.cs), [Sample Wpf IStartup](https://github.com/edgesharp/EdgeSharp.Samples/blob/main/wpf/EdgeSharp.Wpf.RazorPages.Sample/Startup.cs).

Below snippet is a [Wpf Sample AppBuilder].

````csharp
public partial class App : Application
{
   private OwinAppBuilder<Startup> _owinAppBuilder;
   protected override void OnStartup(StartupEventArgs e)
   {
	_owinAppBuilder = new OwinAppBuilder<Startup>();
	ServiceLocator.Bootstrap(_owinAppBuilder);

	SampleWindow mainWindow = new SampleWindow();
	mainWindow.Show();
  }

  protected override void OnExit(ExitEventArgs e)
  {
	_owinAppBuilder?.Stop();

	base.OnExit(e);
  }
}
	
````
 
Note: It is advisable to create a variable to hold the AppBuilder so that it can be properly stopped on application window exit. 
How and where the AppBuilder is created follows no particular pattern - what is important is the the bootstrapper must be called before the main window hosting WebView2 is created.

````csharp
ServiceLocator.Bootstrap(_owinAppBuilder);
````

<a name="registerOwinScheme">

## Register Owin Scheme

 To register a Owin resource Scheme, it requires
- Scheme - e.g http, https
- Host - e.g edgesharp.com, mycustom.com - these are arbitrary/fake hostnames that are not expected to be real hostnames.
- Folder - null. It is redundant - unused
- Scheme type - Owin. Other scheme types can be found at: [UrlSchemeType](https://github.com/edgesharp/EdgeSharp/blob/ba6bb7f38880e34db392d5b7886eb1911d233a85/src/EdgeSharp.Core/Infrastructure/UrlSchemeType.cs#L6).
 
Following will use:
Scheme| Host| Folder | Scheme Type
:-- | :-- | :--| :-- 
http| edgesharp.com| null| Owin

````csharp
var config = new Configuration();
var aspNetCoreScheme = new UrlScheme("http", "edgesharp.com", UrlSchemeType.Owin);
config.UrlSchemes.Add(localResource);
config.StartUrl = "http://edgesharp.com/";

````

Note: EdgeSharp registers Scheme: "https"; Host: "edgesharp.owin.com" [by default](https://github.com/edgesharp/EdgeSharp/blob/ba6bb7f38880e34db392d5b7886eb1911d233a85/src/EdgeSharp.Core/Defaults/Configuration.cs#L51), so developers do not need to register a new one if they are fine using the default.

If this default is used, the start url will be:

````csharp
config.StartUrl = ""https://edgesharp.owin.com/";
````