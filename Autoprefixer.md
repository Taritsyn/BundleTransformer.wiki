[BundleTransformer.Autoprefixer](http://nuget.org/packages/BundleTransformer.Autoprefixer/) contains one postprocessor-adapter for postprocessing of CSS code - `AutoprefixCssPostProcessor`.
This adapter makes actualization of vendor prefixes in CSS code by using the [Autoprefixer Host for .NET](https://github.com/Taritsyn/AutoprefixerHost) version 1.1.10 (supports the [Andrey Sitnik's Autoprefixer](https://github.com/postcss/autoprefixer) version 9.8.5).

As a JS engine is used the [JavaScript Engine Switcher](http://github.com/Taritsyn/JavaScriptEngineSwitcher) library. For correct working of this module, you need to install one of the following NuGet packages: [JavaScriptEngineSwitcher.Msie](http://nuget.org/packages/JavaScriptEngineSwitcher.Msie) (only in the Chakra “Edge” JsRT mode), [JavaScriptEngineSwitcher.V8](http://nuget.org/packages/JavaScriptEngineSwitcher.V8) or [JavaScriptEngineSwitcher.ChakraCore](http://nuget.org/packages/JavaScriptEngineSwitcher.ChakraCore/) (while it is recommended to use version 3.1.1).
After package is installed and [JS engine is registered](http://github.com/Taritsyn/JavaScriptEngineSwitcher/wiki/Registration-of-JS-engines), need set a name of JS engine (for example, `MsieJsEngine`) to the `name` attribute of `/configuration/bundleTransformer/autoprefixer/jsEngine` configuration element in the `Web.config` file.

To make `AutoprefixCssPostProcessor` is one of the default CSS postprocessors, you need to make changes to the `Web.config` file. In the `defaultPostProcessors` attribute of `/configuration/bundleTransformer/core/css` element must be add `AutoprefixCssPostProcessor` to end of comma-separated list (for example, `defaultPostProcessors="UrlRewritingCssPostProcessor,AutoprefixCssPostProcessor"`).

Additionally, you can specify the browser conditional expressions in the `Web.config` file (in the Visual Studio supported IntelliSense):

![BundleTransformer.Autoprefixer options in the Web.config file](https://raw.githubusercontent.com/Taritsyn/BundleTransformer/master/images/wiki/bundletransformer_autoprefixer_options_in_web_config_file.png)

To clean CSS from any vendor prefixes, you just need to add the one conditional expression is equal to `none`:

```xml
<configuration>
	…
	<bundleTransformer xmlns="http://tempuri.org/BundleTransformer.Configuration.xsd">
		…
		<autoprefixer>
			<browsers>
				<add conditionalExpression="none" />
			</browsers>
			…
		</autoprefixer>
		…
	</bundleTransformer>
	…
</configuration>
```