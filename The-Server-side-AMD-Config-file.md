The server-side AMD configuration is a JavaScript object that closely mirrors the client-side AMD configuration as detailed on the [RequreJS](http://requirejs.org/) web site and defines the paths and packages that relate AMD module identifiers to JavaScript and other resources, however, instead of specifying web resources, the server-side AMD config specifies URIs to resources on the server.  The config file itself is specified as a resource URI.  If the URI is not absolute (i.e. protocol specified), then the it is assumed to reside in the OSGi bundle that contains the plugin.xml defining the servlet.
Server-side resources are specified using Universal Resource Identifiers (URIs) as specified by the java.net.URI class.  The Aggregator provides support for URIs using the standard **file** protocol for files that reside on the server's file system, and the non-standard, Aggregator defined, **namedbundleresource** protocol for resources residing in OSGi bundles.

The URI to the server-side AMD config file is specified using the **config** [servlet init-param](servlet-init-params) in the &lt;servlet&gt; element defining the servlet.

## The namedbundleresource protocol

The **namedbundleresource** protocol allows resources to be specified using the bundle symbolic name that the resource is contained in.  A **namedbundleresource** URI looks similar to the following:
<pre>
namedbundleresource://com.ibm.jaggr.sample.dojo/WebContent/dojo-release-1.8.0-src/dojo
</pre>
which specifies the resource path **dojo** within the OSGi bundle with the symbolic name **com.ibm.jaggr.sampled.dojo**.  URIs specified using the **namedbundleresource** protocol are not universal because multiple resources residing in different bundles using the same symbolic name may exist, and which resource the URI resolves to depends on the behavior of the OSGi class loader as it relates to resolving bundles.  This ambiguity violates the rules governing URIs.  It is, never the less, convenient to be able to specify resources that reside in named bundles using the URI syntax, so the Aggregator supports the use of the **namedbundleresource** protocol for URIs specified within the server-side AMD config file.  The ambiguity around which bundle to use is dealt with by ensuring that the class loader of the application's bundle (the bundle containing the plugin.xml defining the servlet) is always used to load the bundle whose name is specified in the host part of the URI.

## Other URI protocols

The Aggregator may be extended using the [com.ibm.jaggr.service.resourcefactory](Extensibility#wiki-resourcefactory) extension point to support additional URI protocols, providing the ability to extend support to include resources residing within jar files, databases, etc.  The default **file** and **namedbundleresource** protocols are supported using classes that implement this extension.

## Variable property substitution

Strings of the form ${<i>propertyName</i>} may appear anywhere within the config JavaScript and will be replaced with the value of the named property.  The value is obtained by calling BundleContext.getPropery() using the BundleContext of the contributing bundle, or if the named property is not defined there, then by calling any registered OSGi services that support the [com.ibm.jaggr.service.IVariableResolver](http://openntf.github.io/JavascriptAggregator/jaggr-service/apidocs/index.html?com/ibm/jaggr/service/IVariableResolver.html) interface.  Variable property substitution is performed before script evaluation.  If a value cannot be found for a named property, then the string is left un-modified.

## <a id="scopedvars"></a>Scoped variables

When the server-side config javascript is being evaluated, the following JavaScript variables are defined and in scope, and may be referenced by JavaScript expressions in your config:
<dl>
<dt>initParams</dt><dd>An object of the name-value pairs defined in the <a href="servlet-init-params">servlet-init-params</a></dd>
<dt>options<dt><dd>An object of the name-value pairs defined in the Aggregator <a href="Options">options</a></dd>
<dt>headers</dt><dd>An object of the name-value pairs specified in the bundle manifest for the contributing bundle (i.e. the bundle that instantiated the servlet)</dd>
<dt>console</dt><dd>An object containing logging methods such as error, warn, info and log.  These methods can be used to write messages to the server logs from javascript code in the config</dd>
</dl>

## <a id="override"></a>Override URIs

The **baseUrl**, **paths** and **location** properties specify resource URIs which may be either a string value, or a two element array of strings specifying primary and override URIs.  The idea behind override URIs is to facilitate product customization by supporting a location on the file system where customized resources may be placed.  Resources that exist in the override locations will be used instead of the corresponding resources in the location specified by the primary URI.  In this scenario, the primary URI typically specifies an OSGi bundle, using the namedbundleresource URI scheme, while the override URI specifies a customization area on the server's file system.

## Config properties
&nbsp;<table align="left" border="1" cellpadding="1" cellspacing="1" style="width: 99%; margin-bottom: 1em;">
			<thead>
				<tr>
					<th scope="col" style="width: 100px;">
						Property Name</th>
					<th scope="col">
						Description</th>
				</tr>
			</thead>
			<tbody>
				<tr>
					<td>
						<strong>baseUrl</strong></td>
					<td>
							The base URI to use for all relative URIs specified in this config.  If <strong>baseUrl</strong> is not absolute, then it is assumed to be relative to the root of the bundle defining the servlet.  Note that the property name specifies Url, with a lower-case L, instead of URI with an upper-case i, to maintain symmetry with the client-side config.  This property may specify a single URI or primary and override URIs as described in <a href="#override">Override URIs.</a>
&nbsp;
							Files and folders located under the folder specified by <strong>baseUrl</strong> are not scanned when the Aggregator builds the module dependency map used for <a href="Require-list-expansion">require list expansion</a> unless the <strong>depsIncludeBaseUrl</strong> property is specified with a value of true.
					</td>
				</tr>
				<tr>
					<td>
						<strong>paths</strong></td>
					<td>
						Path mappings for module names to resource URIs. The path URIs are assumed to be relative to baseUrl, unless the URI starts with a "/" or specfies a protocol.  Path entries may specify a single URI or primary and override URIs as described in <a href="#override">Override URIs</a>.  If a relative override is specified, then it is relative to the override URI of the baseUrl property if there is one, else it is relative to the primary URI of the base property.</td>
				</tr>
				<tr>
					<td>
						<strong>packages</strong></td>
					<td>
						Defines the packages for the application.  A package can be assocated with a module name/prefix.  The package config can specify the following properties for a specific package:
						<ul>
							<li>
								<strong>name</strong>: The name of the package (used for the module name/prefix mapping)</li>
							<li>
								<strong>location</strong>: The location URI on the server. Locations are relative to the baseUrl configuration value, unless they contain a protocol or start with a front slash (/).  Location entries may specify a single URI or primary and override URIs as described in <a href="#override">Override URIs</a>.  If a relative override is specified, then it is relative to the override URI of the baseUrl property if there is one, else it is relative to the primary URI of the base property.</li>
							<li>
								<strong>main</strong>: The module id that should be used when someone does a require for the package.  The default value is "./main", so only specify it if it differs from the default. Note that unlike <strong>location</strong>, which specifies the URI to a resource on the server, <strong>main</strong> specifies a module id that is mapped to a server resource using the defined <strong>paths</strong> and <strong>packages</strong>.  It may specify a relative module id, in which case it is combined with the package name, or a non-relative module id, in which case it is used as specified.</li>
						</ul>
					</td>
				</tr>
				<tr>
					<td>
						<strong>aliases</strong></td>
					<td>
						Specifies an array of vector pairs with alias mappings.  Each array entry is a two element array with the first element specifying the string to replace, and the second element specify the replacement.  Two forms of alias mappings are supported.  The first form is a simple string substitution mapping with the first entry specifying the string to replace and the second specifying the string to replace it with.  For example:
<pre>
aliases: [
    ["text", "dojo/text"]
]
</pre>
The second form allows for regular expression pattern mapping and the specification of the replacement as a string or as a function, For replacement functions, the <span style="font-family:courier new,courier,monospace;">has()</span> function may be called to query the feature set specified in the request.  Note that unlike the <span style="font-family:courier new,courier,monospace;">has()</span> function on the client, this <span style="font-family:courier new,courier,monospace;">has()</span> function returns either a boolean value, representing the value of the feature on the client after cooercing the value to a boolean type, or undefined if the feature was not specified in the request.
<pre>
aliases: [
    [/^(.*)\/foo\/(.*)$/, "$1/bar/$2"]
    [/^(.*)\/backend\/(.*)$/, 
        function($0,$1,$2){
            return $1+(has("foo")?"/foo/":(has("bar")?
                      "/bar/":"/backend/"))+$2;
        }
    ]
]
</pre>
Server-side aliases are provided in support of client-side aliases, which are supported by some AMD loaders including the Dojo loader.  In general, server-side and client-side aliases should produce the same mappings.  Because client-side aliases are resolved on the client before modules are requested, server-side aliases are not used to find requested modules.  Instead, they are used in <a href="Require-list-expansion">require list expansion</a>, in order to correctly identify dependent modules so that their dependencies may be expanded within the require list of another module.  An important significance of this detail is that if the mappings produced by an alias resolver are conditional upon the has.js feature set provided in the request, then the conditioned feature tests must be defined on the client for the request containing the require call that gets expanded to include the aliased module. This can occur well before the request for the aliased module itself.  For this reason, server-side alias resolvers should always be implemented in such a way that alias resolution fails (and the module path is not changed) if the tests for the conditioned feature(s) are not yet defined.  This will cause the aliased resource's dependencies to not be expanded in the require list (because it won't be found on the server) instead of potentially expanding the dependencies for the wrong module.
						<p>Regular expressions specified in alias mappings are evaluated using Java regular expression classes for performance reasons, so you need to be aware of the subtle differences between java and javascript regular expressions.</p>
						<p>In addition to the JavaScript variables defined in <a href="#scopedvars">Scoped variables</a> above, the following variables are defined and in scope and may be referenced by your alias resolver function:</p>
						<ul>
							<li>
								has - function to test if a specified feature is defined in the feature set provided with the request</li>
							<li>
								&lt;user-defined&gt; - Any variables that you defined within your server-side config JavaScript and placed in global scope.</li>
						</ul>
					</td>
				</tr>
				<tr>
					<td>
						<strong>depsIncludeBaseUrl</strong></td>
					<td>
						Optional. If specified with a value of true, then the files and folders under the directory specified by <strong>baseUrl</strong> will be scanned when the Aggregator builds the module dependency map used for <a href="Require-list-expansion">require list expansion</a>.  If false, then only the paths specified by the <strong>paths</strong> and <strong>packages</strong> properties are scanned.  The default value is false.</td>
				</tr>
				<tr>
					<td>
						<strong>expires</strong></td>
					<td>
						Optional. Specifies the number of seconds in the future that cached responses in third-party caches should be validated by the server.  Specifically, it specifies the value of the Cache-Control:max-age header that is returned with Aggregator responses.  If this property is not specified, then no Cache-Control:max-age header is returned in the response.</td>
				</tr>
				<tr>
					<td>
						<strong>deps</strong></td>
					<td>
						Optional.  This property is analogous to the client-side AMD config <strong>deps</strong> property, which specifies the modules that should be loaded before the application's require.callback method is called.  On the server, this property is used to trim the list of expanded dependencies for all <a href="Require-list-expansion">require list expansions</a>.  Any modules listed here, along with the nested dependencies of the listed modules, will be excluded from expanded require lists for all require() calls in the application.  In general, the client-side and server-side AMD configs should both specify the same modules in the <strong>deps</strong> property, although, this is not a requirement.</td>
				</tr>
				<tr>
					<td>
						<strong>coerceUndefinedToFalse</strong></td>
					<td>
						If true, then the Aggregator will treat undefined features as if they were defined with a value of false. This applies to has.js feature trimming of javascript code. If this value is false, then has.js conditionals for undefined features are left unchanged. If the value is true, then conditionals involving undefined features are trimmed based on the value of the feature evaluating to false.  The default value for this option is false.</td>
				</tr>
				<tr>
					<td>
						<strong>cacheBust</strong></td>
					<td>
						An arbitrary string specified by the application that is associated with the serialized meta-data for Aggregator caches and the module dependency maps.  When these data structures are de-serialized on server restarts, the saved value is compared against the value that is read from the current config, and if the values don't match, then the de-serialized data is discarded and the caches and dependency maps are deleted and rebuilt.</td>
				</tr>
				<tr>
					<td>
						<strong>notice</strong></td>
					<td>
							Specifies a URI to a resource containing arbitrary text that is included at the beginning of every Aggregator response.  The notice text should be in the form of a JavaScript block comment.  The Aggregator does not do any processing on the notice text.
							<p>If the URI is relative, it is assumed to be relative to the location of the config file.</p>
					</td>
				</tr>
				<tr>
					<td>
						<strong>textPluginDelegators</strong></td>
					<td>
							Specifies an array of loader plugin module ids that delegate to the default text loader plugin.  When performing dependency expansion of modules specified using the <strong>required</strong> <a href="Servlet-Query-Args">URL query arg</a>, required modules that specify plugins included in this list will be included in the response as if they were required by the text plugin.</td>
				</tr>
				<tr>
					<td>
						<strong>jsPluginDelegators</strong></td>
					<td>
							Specifies an array of loader plugin module ids that delegate to the AMD loader for javascript modules.  An example of such a plugin is the i18n loader plugin (although this plugin is added automatically to jsPluginDelegators and so does not need to be explicitly specified in the config file).  When performing dependency expansion of modules specified using the <strong>required</strong> <a href="Servlet-Query-Args">URL query arg</a>, required modules that specify plugins included in this list will be included in the response as if they were required by the default AMD loader for javascript modules.</td>
 				<tr>
					<td colspan="2">
						Aggregator extensions may support additional properties.  For example, the <a href="CSS-Optimizations">CSS module builder</a> supports config properties for controlling in-lining of image references and imported CSS.</td>
				</tr>
			</tbody>
		</table>&nbsp;
## Config file example
<pre>
{
    /*
     * Paths are relative the WebContent folder of the bundle containing this config.
     */
    baseUrl: ['WebContent', '${MYAPP_CUSTOMIZATIONS}'],
   
    packages: [
        {
            name: 'dojo',
            location: ['namedbundleresource://org.dojo-1.8.res/WebContent/dojo', 'dojo'],
            lib: '.'
        },
        {
            name: 'dijit',
            location: ['namedbundleresource://org.dojo-1.8.res/WebContent/dijit', 'dijit'],
            lib: '.'
        },

        {
            name: 'dojox',
            location: ['namedbundleresource://org.dojo-1.8.res/WebContent/dojox', 'dojox'],
            lib: '.'
        }
    ],

    paths: {
        "css": "js/css"   // uses override path derived from baseUrl (i.e. ${MYAPP_CUSTOMIZATIONS}/js/css)
    },
    expires: 3153600,
    cacheBust: headers["Bundle-Version"]
}
</pre>
## Defining JavaScript variables that may be referenced by alias resolver functions

The following example shows how you can define a JavaScript function that can later be called from within an alias resolver function:
<pre>
(function() {
    /* Define transform function in global scope */
    function transform(a, b, c) {
        a+(has("foo")?"/foo/":(has("bar")?"/bar/":c))+b
    };

    return {
        baseUrl: '...',
   
        packages: [...],

        aliases: [
            [/^(.*)\/backend\/(.*)$/, function($0,$1,$2){return transform($1, $2, '/backend/');}],
        ],
    };
})();
</pre>