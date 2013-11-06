 The Aggregator may be extended by third-parties to provide additional functionality not available with the base implementation.  Extensions are implemented though the Eclipse extension registry by OSGi bundles providing extensions for the following Aggregator extension points:

## Aggregator Extension-points
### <a id="modulebuilder"></a><u>com.ibm.jaggr.service.modulebuilder</u>
<pre>
    &lt;extension
           id="default.modulebuilders"
           point="com.ibm.jaggr.service.modulebuilder"&gt;
           &lt;builder extension="js"
               class="com.ibm.jaggr.service.impl.modulebuilder.javascript.I18nModuleBuilder"/&gt;
           &lt;builder extension="js"
               class="com.ibm.jaggr.service.impl.modulebuilder.javascript.JavaScriptModuleBuilder"/&gt;
           &lt;builder extension="css"
               class="com.ibm.jaggr.service.impl.modulebuilder.css.CSSModuleBuilder"/&gt;
           &lt;builder extension="*"
               class="com.ibm.jaggr.service.impl.modulebuilder.text.TextModuleBuilder"/&gt;
   &lt;/extension&gt;
</pre>
The module type is determined by the file type of the module resource (e.g. css, js, html, etc.).  The default module type of '*' is recognized as matching any module type that does not match another registered extension.

Applications specify the id(s) of module builder extension(s) used by the application using one or more **modulebuilders** [servlet init-params]{Servlet-init-params).  If no **modulebuilders** servlet init-param is specified, then the **default.modulebuilders** extension defined in the aggregator's plugin.xml is used.

Extension are required to provide an implementation of [com.ibm.jaggr.service.modulebuilder.IModuleBuilder](http://openntf.github.io/JavascriptAggregator/jaggr-service/apidocs/index.html?com/ibm/jaggr/service/modulebuilder/IModuleBuilder.html)

### <a id="resourcefactory"></a><u>com.ibm.jaggr.service.resourcefactory</u>

This extension point allows third-parties to provide support for additional resource respository types as identified by the protocol, or scheme, portion of resource URIs.  The Aggregator provides support for resources residing on the server's file system and in OSGi bundles.  Extensions could provide additional support for resources residing in zip files or in databases.  The following markup declaring the default resourcefactory extensions is from the Aggregator's plugin.xml:
<pre>
   &lt;extension
   		id="default.resourcefactories" 
   		point="com.ibm.jaggr.service.resourcefactory"&gt;
   		&lt;factory scheme="file"
   			class="com.ibm.jaggr.service.impl.resource.FileResourceFactory"/&gt;
   		&lt;factory scheme="bundleentry" 
   			class="com.ibm.jaggr.service.impl.resource.BundleResourceFactory"/>&gt;
   		&lt;factory scheme="bundleresource"
   			class="com.ibm.jaggr.service.impl.resource.BundleResourceFactory"/>&gt;
   		&ltfactory scheme="namedbundleresource"
   			class="com.ibm.jaggr.service.impl.resource.BundleResourceFactory"/&gt;
   &lt/extension&gt;
</pre>
Applications specify the id(s) of resourcefactory extension(s) used by the application using one or more **resourcefactories** [servlet init-params](Servlet-init-params).  If no **resourcefactories** servlet init-param is specified, then the **default.resourcefactories** extension defined in the aggregator's plugin.xml is used.

Extension are required to provide an implementation of [com.ibm.jaggr.service.resource.IResourceFactory](http://openntf.github.io/JavascriptAggregator/jaggr-service/apidocs/index.html?com/ibm/jaggr/service/resource/IResourceFactory.html).

### <a id="httptransport"></a><u>com.ibm.jaggr.service.httptransport</u>

This extension point allows third-parties to provide support for additional HTTP Transports.  The HTTP Transport is the Aggregator component that interfaces with the client-side AMD loader.  It provides the implementation for the client-side AMD loader extension, which is responsible for composing the HTTP requests that the loader sends to the Aggregator, and it is responsible for parsing and iterpreting the request on the server, converting URL request parameters into interface defined request attributes.

The following markup declaring the default HTTP transport is from the Aggregator's plugin.xml:
<pre>
   &lt;extension
   		id="dojo.httptransport"
   		point="com.ibm.jaggr.service.httptransport"&gt;
   		&lt;transport path="combo"
   		    class="com.ibm.jaggr.service.impl.transport.DojoHttpTransport"/&gt;
   &lt;/extension&gt;
</pre>
Applications specify the id of the transport extension used by the application using the **httptransport** [servlet init-param](Servlet-init-param).  If no **httptransport** servlet init-param is specified, then the **dojo.httptransport** extension defined in the aggregator's plugin.xml is used.

Extensions are required to provide an implementation of [com.ibm.jaggr.service.transport.IHttpTransport](http://openntf.github.io/JavascriptAggregator/jaggr-service/apidocs/index.html?com/ibm/jaggr/service/transport/IHttpTransport.html).
