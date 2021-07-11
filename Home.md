- [Important](#important)
- [Prerequisites](#prerequisites)
- [Create a blank Project](#createBlankProject)
- [Configuration Manager](#configurationManager)
- [Installing NuGet packages](#installNugetPackages)
- [Setting up Required Project files](#setupProjectFiles)
- [Run Application](#runApplication)
- [Remove Console Window](#removeConsole)

<a name="important">

## Important

*Some notes before starting off.*
* Visual Studio 2019 or Visual Studio Code is preferred but any editor can be used.
* With EdgeSharp you can create x64/x86 applications. The guide here is for x64 but applies to x86 too.
* While this article doesn't cover .NET Framework development, the project setup is fairly the same.

<a name="prerequisites">

## Prerequisites

Before running EdgeSharp, ensure that [WebView2 Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/) is installed.

- If the Evergreen WebView2 Runtime is preferred, all that is required is to ensure that the [Win32 SDK Version](https://github.com/edgesharp/EdgeSharp/blob/af12bba0377510dddc6d4a2f68201afd262a4aad/src/EdgeSharp/EdgeSharp.csproj#L34), [WinForm SDK Version](https://github.com/edgesharp/EdgeSharp/blob/af12bba0377510dddc6d4a2f68201afd262a4aad/src/EdgeSharp.WinForms/EdgeSharp.WinForms.csproj#L23) or [Wpf SDK Version](https://github.com/edgesharp/EdgeSharp/blob/af12bba0377510dddc6d4a2f68201afd262a4aad/src/EdgeSharp.Wpf/EdgeSharp.Wpf.csproj#L21) matches the installed runtime version. Use [Release Notes](https://docs.microsoft.com/en-us/microsoft-edge/webview2/release-notes) to match SDK to Runtime Version.

- For other distribution/installation options please see -  https://docs.microsoft.com/en-us/microsoft-edge/webview2/concepts/distribution

- If non Evergreen WebView2 Runtime option is chosen, then the developer need to ensure that the runtime location is properly configured - [WebView2CreationOptions](https://github.com/edgesharp/EdgeSharp/blob/af12bba0377510dddc6d4a2f68201afd262a4aad/src/EdgeSharp.Core/Configuration/WebView2CreationOptions.cs#L53).


<a name="createBlankProject">

## Create a blank project

To create a new project, you will need to create a .NET 5 Console Project

> If .NET Core is not installed (for ex. running an older version of Visual Studio) you can acquire it from the Visual Studio Installer or you can downloaded it from [https://dotnet.microsoft.com/download/dotnet/5.0)](https://dotnet.microsoft.com/download/dotnet/5.0).


<a name="configurationManager">

## Configuration Manager

To make sure that Visual Studio builds the application for 64-bit, we will need to define this in the **Configuration Manager**

<a name="installNugetPackages">

## Installing NuGet packages

**Note**: This guide is for EdgeSharp W32, please see [WinForm Sample](https://github.com/edgesharp/EdgeSharp.Samples/tree/main/winform/EdgeSharp.WinForms.Sample) or [WPF Sample](https://github.com/edgesharp/EdgeSharp.Samples/tree/main/wpf/EdgeSharp.Wpf.Sample) for WinForm and WPF.

| Package | Version | Package Manager | Type
|---|---|---|---|
| EdgeSharp | ![Nuget](https://img.shields.io/nuget/v/EdgeSharp.svg) | `Install-Package EdgeSharp -Version 0.9.0` | `Win32` |
| EdgeSharp.WinForms | ![Nuget](https://img.shields.io/nuget/v/EdgeSharp.WinForms.svg) | `Install-Package EdgeSharp.WinForms -Version 0.9.0` | `WinForm` |
| EdgeSharp.Wpf | ![Nuget](https://img.shields.io/nuget/v/EdgeSharp.Wpf.svg) | `Install-Package EdgeSharp.Wpf -Version 0.9.0` | `WPF` |
>Or install through the NuGet Package Manager GUI

<a name="setupProjectFiles">


## Setting up Required Project files

    app/
        index.html
    SampleEdgeSharpConfig.cs
    SampleEdgeSharpApp.cs
    Program.cs

1. Create a folder called **app** and in it a html file **index.html** 

````html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <title>EdgeSharp</title>
</head>

<body>
    Hello World!
</body>

</html>
````
Make sure that the **index.html** file has **Copy to Output Directory** set to **Copy Always**. You can check this through the file's **Properties Window** (Right-click on the file and choose **Properties**).


2. Next open Program.cs, and replace the default code with the snippet below.

````csharp
using EdgeSharp.Core;

namespace SimpleEdgeSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            // basic example of the application builder
           AppBuilder
            .Create()
            .UseConfig<SampleEdgeSharpConfig>()
            .UseApp<SampleEdgeSharpApp>()
            .Build()
            .Run(args);
        }
    }
}
````

3. And create the **SampleEdgeSharpApp** class.

````csharp
using EdgeSharp;
using System;

namespace SimpleEdgeSharp
{
    class DemoEdgeSharpApp : EdgeSharpBasicApp
    {
        public override void ConfigureServices(IServiceCollection services)
        {
            base.ConfigureServices(services);
            // other service configuration can be placed here
        }
    }
}
````

4. And create the **SampleEdgeSharpConfig** class.

     **Note:** Adding a custom [Configuration](https://github.com/edgesharp/EdgeSharp/blob/main/src/EdgeSharp.Core/Configuration/IConfiguration.cs) class is optional. If a new start url is not set, bing.com will be launched by default.

````csharp
using EdgeSharp.Core.Defaults;
using EdgeSharp.Core.Infrastructure;
using System;

namespace SimpleEdgeSharp
{
    class SampleEdgeSharpConfig: Configuration
    {
        public SampleEdgeSharpConfig() : base()
        {
            // var localResource = new UrlScheme("http", "app", null, UrlSchemeType.ResourceRequest);
            var hostToFolderscheme = new UrlScheme("http", "app", "app", UrlSchemeType.HostToFolder);

            //  UrlSchemes.Add(localResource);
            UrlSchemes.Add(hostToFolderscheme);
            StartUrl = "http://app/index.html";
        }
    }
}
````
[SimpleEdgeSharp.zip](https://github.com/edgesharp/EdgeSharp/blob/main/Screenshots/SimpleEdgeSharp.zip)


<a name="runApplication">

## Run Application

You are now ready to build/debug the demo application.


<a name="removeConsole">

## Remove Console Window

You can remove the console window by changing the **Output type** of the **project** from **Console Application** to **Windows Application** (Right-click on the project and choose **Properties**)

