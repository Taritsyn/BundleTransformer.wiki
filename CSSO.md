[BundleTransformer.Csso](https://www.nuget.org/packages/BundleTransformer.Csso) contains one minifier-adapter for minification of CSS code - `KryzhanovskyCssMinifier`.
`KryzhanovskyCssMinifier` is based on the Sergey Kryzhanovsky's [CSSO](https://github.com/css/csso) (CSS Optimizer) version 3.2.0.

As a JS engine is used the [JavaScript Engine Switcher](https://github.com/Taritsyn/JavaScriptEngineSwitcher) library.
For correct working of this module, you need to install one of the following NuGet packages:

 * [JavaScriptEngineSwitcher.ChakraCore](https://www.nuget.org/packages/JavaScriptEngineSwitcher.ChakraCore)
 * [JavaScriptEngineSwitcher.Jint](https://www.nuget.org/packages/JavaScriptEngineSwitcher.Jint)
 * [JavaScriptEngineSwitcher.Msie](https://www.nuget.org/packages/JavaScriptEngineSwitcher.Msie) (only in the Chakra modes)
 * [JavaScriptEngineSwitcher.V8](https://www.nuget.org/packages/JavaScriptEngineSwitcher.V8)

After package is installed and [JS engine is registered](https://github.com/Taritsyn/JavaScriptEngineSwitcher/wiki/Registration-of-JS-engines), need set a name of JS engine (for example, `MsieJsEngine`) to the `name` attribute of `/configuration/bundleTransformer/csso/jsEngine` configuration element in the `Web.config` file.

To make `KryzhanovskyCssMinifier` is the default CSS minifier, you need to make changes to the `Web.config` file.
In the `defaultMinifier` attribute of the `/configuration/bundleTransformer/core/css` element must be set value equal to `KryzhanovskyCssMinifier`.