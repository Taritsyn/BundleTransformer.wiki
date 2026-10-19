[BundleTransformer.Handlebars](https://www.nuget.org/packages/BundleTransformer.Handlebars) contains one translator-adapter - `HandlebarsTranslator` (supports the [Handlebars](https://handlebarsjs.com/) version 4.7.10).
This adapter makes translation of Handlebars templates to JS code.
Also contains the `HandlebarsAssetHandler` debugging HTTP handler, which is responsible for text output of translated Handlebars asset.

Files whose names start with an underscore are compiled as the globally defined partials (first underscore are removed from the template name).

As a JS engine is used the [JavaScript Engine Switcher](https://github.com/Taritsyn/JavaScriptEngineSwitcher) library.
For correct working of this module, you need to install one of the following NuGet packages:

 * [JavaScriptEngineSwitcher.ChakraCore](https://www.nuget.org/packages/JavaScriptEngineSwitcher.ChakraCore)
 * [JavaScriptEngineSwitcher.Jint](https://www.nuget.org/packages/JavaScriptEngineSwitcher.Jint)
 * [JavaScriptEngineSwitcher.Msie](https://www.nuget.org/packages/JavaScriptEngineSwitcher.Msie) (only in the Chakra JsRT modes)
 * [JavaScriptEngineSwitcher.V8](https://www.nuget.org/packages/JavaScriptEngineSwitcher.V8)

After package is installed and [JS engine is registered](https://github.com/Taritsyn/JavaScriptEngineSwitcher/wiki/Registration-of-JS-engines), need set a name of JS engine (for example, `MsieJsEngine`) to the `name` attribute of `/configuration/bundleTransformer/handlebars/jsEngine` configuration element in the `Web.config` file.

To use a debugging HTTP handlers in the IIS Classic mode (this also applies to the XSP web server for [Mono](https://www.mono-project.com/)), you need add to the `/configuration/system.web/httpHandlers` element of the `Web.config` file a following code:

```xml
<add path="*.handlebars" verb="GET"
  type="BundleTransformer.Handlebars.HttpHandlers.HandlebarsAssetHandler, BundleTransformer.Handlebars" />
<add path="*.hbs" verb="GET"
  type="BundleTransformer.Handlebars.HttpHandlers.HandlebarsAssetHandler, BundleTransformer.Handlebars" />
```