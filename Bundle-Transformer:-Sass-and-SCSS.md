[BundleTransformer.SassAndScss](http://nuget.org/packages/BundleTransformer.SassAndScss) contains one translator-adapter - `SassAndScssTranslator`. This adapter makes translation of Sass and SCSS code to CSS code by using the [LibSass Host for .NET](http://github.com/Taritsyn/LibSassHost) version 1.1.3 (supports the [LibSass](http://sass-lang.com/libsass) version 3.4.7). Also contains the `SassAndScssAssetHandler` debugging HTTP handler, which is responsible for text output of translated Sass or SCSS asset.

This package does not contain the native implementations of LibSass for Windows. Therefore, you need to choose and install the most appropriate package(s) for your platform. The following packages are available:

 * [LibSassHost.Native.win-x86](http://nuget.org/packages/LibSassHost.Native.win-x86/)
 * [LibSassHost.Native.win-x64](http://nuget.org/packages/LibSassHost.Native.win-x64/)

For correct working of the LibSass Host under Windows requires `msvcp140.dll` assembly from the [Visual C++ Redistributable for Visual Studio 2015](https://www.microsoft.com/en-us/download/details.aspx?id=53840).

In case, if you are running the BundleTransformer.SassAndScss on [Mono](http://www.mono-project.com/) for Unix-like operating systems, then you should read the [“Installation > Mono support”](https://github.com/Taritsyn/LibSassHost#mono-support) section of LibSass Host's documentation.

To use a debugging HTTP handlers in the IIS Classic mode (this also applies to the XSP web server for Mono), you need add to the `/configuration/system.web/httpHandlers` element of the `Web.config` file a following code:

```xml
<add path="*.sass" verb="GET"
	type="BundleTransformer.SassAndScss.HttpHandlers.SassAndScssAssetHandler, BundleTransformer.SassAndScss" />
<add path="*.scss" verb="GET"
	type="BundleTransformer.SassAndScss.HttpHandlers.SassAndScssAssetHandler, BundleTransformer.SassAndScss" />
```