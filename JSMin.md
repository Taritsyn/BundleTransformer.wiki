[BundleTransformer.JsMin](https://www.nuget.org/packages/BundleTransformer.JsMin) contains one minifier-adapter - `CrockfordJsMinifier`.
This adapter performs minification of JS code by using the [JSMin for .NET](https://github.com/Taritsyn/JSMin.NET) version 2.2.0 (supports the Douglas Crockford's [JSMin](https://github.com/douglascrockford/JSMin) version of February 25, 2026).

To make `CrockfordJsMinifier` is the default JS minifier, you need to make changes to the `Web.config` file.
In the `defaultMinifier` attribute of the `/configuration/bundleTransformer/core/js` element must be set value equal to `CrockfordJsMinifier`.