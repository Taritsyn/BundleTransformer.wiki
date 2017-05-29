[BundleTransformer.Closure](http://nuget.org/packages/BundleTransformer.Closure) contains 2 minifier-adapters for minification of JS-code: `ClosureRemoteJsMinifier` and `ClosureLocalJsMinifier`. `ClosureRemoteJsMinifier` is based on the [Google Closure Compiler Service API](https://developers.google.com/closure/compiler/docs/gettingstarted_api) and requires a permanent connection to Internet. `ClosureLocalJsMinifier` is based on the [Google Closure Compiler Application](https://developers.google.com/closure/compiler/docs/gettingstarted_app) and for their work requires latest version of `compiler.jar` file.

To make `ClosureRemoteJsMinifier` or `ClosureLocalJsMinifier` is the default JS-minifier, you need to make changes to the `Web.config` file. In the `defaultMinifier` attribute of the `\configuration\bundleTransformer\core\js` element must be set value equal to `ClosureRemoteJsMinifier` or `ClosureLocalJsMinifier`.

To start using `ClosureLocalJsMinifier` need to make the following preliminary work:

 1. On your computer must be installed Java 6 or higher. Latest version of Java can be downloaded at the following URL - [http://www.java.com/download/](http://www.java.com/download/).
 2. You need to download latest version of the Google Closure Compiler Application, which is located on the URL - [http://dl.google.com/closure-compiler/compiler-latest.zip](http://dl.google.com/closure-compiler/compiler-latest.zip).
 3. Unzip the downloaded archive and copy the file `compiler.jar` in some directory on disk of your computer.
 4. In `Web.config` file find the `configuration/bundleTransformer/closure/local` element, then set the `javaVirtualMachinePath` attribute to a value equal to the path to executable file of the Java Virtual Machine (`java.exe`), and set the `closureCompilerApplicationPath` attribute to a value equal to the path to JAR-file of the Google Closure Compiler Application (`compiler.jar`).

Often during the advanced compilation, you need to use the externs files (see [&laquo;Advanced Compilation and Externs&raquo;](http://developers.google.com/closure/compiler/docs/api-tutorial3) and [&laquo;How do I write an externs file?&raquo;](http://github.com/google/closure-compiler/wiki/FAQ#how-do-i-write-an-externs-file)). You can specify the externs files in the `Web.config` file (in the Visual Studio supported IntelliSense):

[![BundleTransformer.Closure options in the Web.config file](http://download-codeplex.sec.s-msft.com/Download?ProjectName=bundletransformer&amp;DownloadId=1441903)](http://taritsyn.files.wordpress.com/2015/03/bundletransformer_closure_options_in_web_config_file.png)

In the `\bundleTransformer\closure\js\commonExternsFiles` element you can specify the paths to externs files, that will be applied to all script assets. The `\bundleTransformer\closure\js\externsFileMappings` element is used for binding externs files to script assets. In the mapping you can bind multiple externs files (separated by commas) to the script.