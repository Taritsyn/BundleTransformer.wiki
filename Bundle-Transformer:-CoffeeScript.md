[BundleTransformer.CoffeeScript](http://nuget.org/packages/BundleTransformer.CoffeeScript) contains translator-adapter `CoffeeScriptTranslator` (supports [CoffeeScript](http://coffeescript.org) version 1.12.6). This adapter makes translation of CoffeeScript-code to JS-code. Also contains HTTP-handler `CoffeeScriptAssetHandler`, which is responsible for text output of translated CoffeeScript-asset.

As a JS-engine is used the [JavaScript Engine Switcher](http://github.com/Taritsyn/JavaScriptEngineSwitcher) library. For correct working of this module is recommended to install one of the following NuGet packages: [JavaScriptEngineSwitcher.Msie](http://nuget.org/packages/JavaScriptEngineSwitcher.Msie), [JavaScriptEngineSwitcher.V8](http://nuget.org/packages/JavaScriptEngineSwitcher.V8) or [JavaScriptEngineSwitcher.ChakraCore](http://nuget.org/packages/JavaScriptEngineSwitcher.ChakraCore/). After package is installed and [JS-engine is registered](http://github.com/Taritsyn/JavaScriptEngineSwitcher/wiki/Registration-of-JS-engines), need set a name of JavaScript engine (for example, `MsieJsEngine`) to the `name` attribute of `/configuration/bundleTransformer/coffeeScript/jsEngine` configuration element.

To use a debugging HTTP-handlers in the IIS Classic mode, you need add to the `/configuration/system.web/httpHandlers` element of the `Web.config` file a following code:

```xml
<add path="*.coffee" verb="GET"
	type="BundleTransformer.CoffeeScript.HttpHandlers.CoffeeScriptAssetHandler, BundleTransformer.CoffeeScript" />
<add path="*.litcoffee" verb="GET"
	type="BundleTransformer.CoffeeScript.HttpHandlers.CoffeeScriptAssetHandler, BundleTransformer.CoffeeScript" />
<add path="*.coffee.md" verb="GET"
	type="BundleTransformer.CoffeeScript.HttpHandlers.CoffeeScriptAssetHandler, BundleTransformer.CoffeeScript" />
```