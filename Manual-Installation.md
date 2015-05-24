If you do not want, or for some reason can not use NuGet or WebActivator then it is possible to install and use `YamlMediaTypeFormatter` without either by compiling and referencing `YamlMediaTypeFormatter` and `YamlDotNet` directly.

*Note: In the examples below, I use the HTTPS Git endpoints for each repository as these provide for the widest support.  It is possible use SSH or Git protocols to clone the repositories although firewalls may interfere with their function.*

To complete the following steps you will at a minimum need MSBuild 14 the easiest way to access this is by installing [Visual Stuido 2015 RC](https://www.visualstudio.com/en-us/downloads/visual-studio-2015-downloads-vs) or use a [Pre-built Azure Image](http://blogs.msdn.com/b/visualstudioalm/archive/2014/06/04/visual-studio-14-ctp-now-available-in-the-virtual-machine-azure-gallery.aspx)

 1. Obtain the `YamlMediaTypeFormatter` solution source code, by cloning the Git repository into an appropriate location, such as `C:\Source`:

        cd C:\Source
        git clone https://github.com/amido/YamlMediaTypeFormatter.git

 2. From PowerShell execute the following command:

        cd YamlMediaTypeFormatter
        ./build.ps1

 3. After the build has completed browse to the following path in PowerShell or Windows Explorer:

        Solutions\Amido.Net.Http.Formatting.YamlMediaTypeFormatter\bin\Release

 4. Copy `Amido.Net.Http.Formatting.YamlMediaTypeFormatter.dll` to a location that you can reference from within your own project.
 5. Add a reference to `Amido.Net.Http.Formatting.YamlMediaTypeFormatter.dll`.
 6. Obtain the `YamlDotNet` solution source code, by cloning the Git repository into an appropriate location such as `C:\Source` using PowerShell:

        cd C:\Source
        git clone https://github.com/aaubry/YamlDotNet.git

 7. Change directory to `YamlDotNet` and execute the command to download and unblock NuGet.exe:

        cd YamlDotNet
        Invoke-WebRequest https://nuget.org/nuget.exe -OutFile nuget.exe
        Unblock-File nuget.exe

 8. Restore NuGet packages:

        & .\nuget.exe restore

 9. Use MSBuild to compile the solution:

        & "${ENV:ProgramFiles(x86)}\MSBuild\14.0\bin\MSBuild.exe" .\YamlDotNet.sln /p:configuration=Release-Signed

 10. After the build has completed browse to the following path in PowerShell or Windows Explorer:

        YamlDotNet\bin\Release-Signed

 11. Copy `YamlDotNet.dll` to a location that you can reference from within your own project.
 12. Add a reference to `YamlDotNet.dll`.
 13. The `MediaTypeFormatter` will need to be registered with ASP.NET Web API, in your `WebApiConfig.cs` at the following code to the `Register` method:

        config.Formatters.Add(new YamlMediaTypeFormatter());