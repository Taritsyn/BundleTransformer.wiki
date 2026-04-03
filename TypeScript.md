[BundleTransformer.TypeScript](https://www.nuget.org/packages/BundleTransformer.TypeScript) contains one translator-adapter - `TypeScriptTranslator` (supports the [TypeScript](https://www.typescriptlang.org/) version 6.0 RTM).
This adapter makes translation of TypeScript code to JS code.
Also contains the `TypeScriptAssetHandler` debugging HTTP handler, which is responsible for text output of translated TypeScript asset.

BundleTransformer.TypeScript does not support external modules (CommonJS, AMD, SystemJS, UMD and ES6 modules).

As a JS engine is used the [JavaScript Engine Switcher](https://github.com/Taritsyn/JavaScriptEngineSwitcher) library.
For correct working of this module, you need to install one of the following NuGet packages:

 * [JavaScriptEngineSwitcher.ChakraCore](https://www.nuget.org/packages/JavaScriptEngineSwitcher.ChakraCore)
 * [JavaScriptEngineSwitcher.Jint](https://www.nuget.org/packages/JavaScriptEngineSwitcher.Jint)
 * [JavaScriptEngineSwitcher.Msie](https://www.nuget.org/packages/JavaScriptEngineSwitcher.Msie) (only in the Chakra modes)
 * [JavaScriptEngineSwitcher.V8](https://www.nuget.org/packages/JavaScriptEngineSwitcher.V8)

After package is installed and [JS engine is registered](https://github.com/Taritsyn/JavaScriptEngineSwitcher/wiki/Registration-of-JS-engines), need set a name of JS engine (for example, `MsieJsEngine`) to the `name` attribute of `/configuration/bundleTransformer/typeScript/jsEngine` configuration element in the `Web.config` file.

To use a debugging HTTP handler in the IIS Classic mode (this also applies to the XSP web server for [Mono](https://www.mono-project.com/)), you need add to the `/configuration/system.web/httpHandlers` element of the `Web.config` file a following code:

```xml
<add path="*.ts" verb="GET"
  type="BundleTransformer.TypeScript.HttpHandlers.TypeScriptAssetHandler, BundleTransformer.TypeScript" />
```

When using the types declared in other files, you need add to code the references to these files by using the "reference" comments, as shown in the following example:

```typescript
/// <reference path="./jquery.d.ts" />
/// <reference path="./ITranslatorBadge.d.ts" />

module TranslatorBadges {
    export class TranslatorBadge implements ITranslatorBadge {
        …
    }
}
```

If you are add TypeScript files to the bundle by using the `IncludeDirectory` method, then I recommend you to use instance of the `ScriptDependencyOrderer` class from the [Arraybracket.Bundling](https://www.nuget.org/packages/Arraybracket.Bundling) project as a bundle orderer:

```csharp
namespace BundleTransformer.Example.Mvc
{
    …
    using Arraybracket.Bundling;
    …

    public class BundleConfig
    {
        public static void RegisterBundles(BundleCollection bundles)
        {
            …
            var tsBundle = new Bundle("~/Bundles/TypeScripts");
            tsBundle.IncludeDirectory("~/Scripts/ts/", "*.ts", true);
            tsBundle.Builder = nullBuilder;
            tsBundle.Transforms.Add(new ScriptTransformer(new []{ "*.d.ts" }));
            tsBundle.Orderer = new ScriptDependencyOrderer();
            bundles.Add(tsBundle);
            …
        }
    }
}
```

This will allow to properly sort TypeScript files in the bundle (on the basis of information, that obtained from the "reference" comments).