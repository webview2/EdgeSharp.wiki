
- [No Configuration](#noConfiguration)
- [Overwriting the Default Configuration](#overwritingDefaultConfiguration)

***

 [WebView2CreationOptions](https://github.com/edgesharp/EdgeSharp/blob/main/src/EdgeSharp.Core/Configuration/WebView2CreationOptions.cs) is class that has collection of commonly configurable WebView2 properties. Most EdgeSharp development may not need to make any changes, but advanced users may have need to make changes here and there. Part or entire [WebView2CreationOptions](https://github.com/edgesharp/EdgeSharp/blob/main/src/EdgeSharp.Core/Configuration/WebView2CreationOptions.cs) can also be overriden in:
 - [Win 32 Window](https://github.com/edgesharp/EdgeSharp/blob/main/src/EdgeSharp/Browser/BrowserWindow.cs)
 - [WinForm Contol](https://github.com/edgesharp/EdgeSharp/blob/main/src/EdgeSharp.WinForms/WebView2Control.cs)
 - [WPF Control](https://github.com/edgesharp/EdgeSharp/blob/main/src/EdgeSharp.Wpf/WebView2Control.cs)

<a name="noConfiguration">

## No Configuration

 The [default values](https://github.com/edgesharp/EdgeSharp/blob/ba6bb7f38880e34db392d5b7886eb1911d233a85/src/EdgeSharp.Core/Configuration/WebView2CreationOptions.cs#L12) will be used.


<a name="overwritingDefaultConfiguration">

## Overwriting the Default Configuration


````csharp
using EdgeSharp;
using EdgeSharp.Core.Configuration;
using EdgeSharp.Core.Defaults;
using System;

namespace MyEdgeSharpApp
{
    class Program
    {
        [STAThread]
        static void Main(string[] args)
        {
            // create a configuration with preset defaults
            var config = new Configuration();

            // your configuration
            config.StartUrl = "https://developer.microsoft.com/en-us/microsoft-edge/webview2/";
            config.WindowOptions.Title = "My Awesome EdgeSharp App!";

            config.WebView2CreationOptions.AdditionalBrowserArguments = "disable-web-security";
            config.WebView2CreationOptions.IsStatusBarEnabled = false;
            //..

            AppBuilder
            .Create()
            .UseConfig<IConfiguration>(config)
            .UseApp<SampleEdgeSharpApp>()
            .Build()
            .Run(args);
        }
    }
}
````