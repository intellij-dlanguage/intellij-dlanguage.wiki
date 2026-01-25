The functionality of IntelliJ D plugin can be enhanced with language servers for D. 

Initially LSP support in Intellij was made available by a third party plugin but more recently Jetbrains have integrated LSP support in to it's Intellij Platform (see: [here](https://plugins.jetbrains.com/docs/intellij/language-server-protocol.html#supported-ides)). 

> The LSP API is publicly available as part of the IntelliJ Platform in the following IDEs: IntelliJ IDEA, WebStorm, PhpStorm, PyCharm, DataSpell, RubyMine, CLion, DataGrip, GoLand, Rider, and RustRover.

Now that it's a supported feature, the IntelliJ D plugin will be adding support for it in a coming release. LSP support for the IntelliJ D plugin is being tracked in the [LSP support via Serve-D](https://github.com/orgs/intellij-dlanguage/projects/1) project. (with current dev work being done in a branch).


## Previous experiments with LSP via DLS:

Some years ago, prior to Jetbrains adding support for LSP as part of the platform, some attempts were made to use another Intellij plugin for adding LSP support and then configuring it to work with [Dls](https://github.com/d-language-server/dls) (serve-d could be done instead now).

The "LSP Support" plugin would need to be installed from IntelliJ marketplace and then configured to point to a locally running D LSP

In settings "Languages & Frameworks -> Language Server Protocol -> Server Definitions" add an entry "Executable" with extension "d" and the path for your D LSP (either Dls or Serve-D).

Make sure to set a timeout value. Eg: In settings "Languages & Frameworks -> Language Server Protocol -> Timeouts" set "Init" value to "60000".