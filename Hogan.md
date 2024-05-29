[BundleTransformer.Hogan](https://www.nuget.org/packages/BundleTransformer.Hogan) contains one translator-adapter - `HoganTranslator` (supports the [Hogan](https://twitter.github.io/hogan.js/) version 3.0.2).
This adapter makes translation of Mustache templates to JS code.
Also contains the `HoganAssetHandler` debugging HTTP handler, which is responsible for text output of translated Mustache asset.

As a JS engine is used the [JavaScript Engine Switcher](https://github.com/Taritsyn/JavaScriptEngineSwitcher) library.
For correct working of this module, you need to install one of the following NuGet packages:

 * [JavaScriptEngineSwitcher.ChakraCore](https://www.nuget.org/packages/JavaScriptEngineSwitcher.ChakraCore)
 * [JavaScriptEngineSwitcher.Jint](https://www.nuget.org/packages/JavaScriptEngineSwitcher.Jint)
 * [JavaScriptEngineSwitcher.Msie](https://www.nuget.org/packages/JavaScriptEngineSwitcher.Msie)
 * [JavaScriptEngineSwitcher.V8](https://www.nuget.org/packages/JavaScriptEngineSwitcher.V8)

After package is installed and [JS engine is registered](https://github.com/Taritsyn/JavaScriptEngineSwitcher/wiki/Registration-of-JS-engines), need set a name of JS engine (for example, `MsieJsEngine`) to the `name` attribute of `/configuration/bundleTransformer/hogan/jsEngine` configuration element in the `Web.config` file.

To use a debugging HTTP handlers in the IIS Classic mode (this also applies to the XSP web server for [Mono](https://www.mono-project.com/)), you need add to the `/configuration/system.web/httpHandlers` element of the `Web.config` file a following code:

```xml
<add path="*.mustache" verb="GET"
  type="BundleTransformer.Hogan.HttpHandlers.HoganAssetHandler, BundleTransformer.Hogan" />
```