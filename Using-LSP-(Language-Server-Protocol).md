The functionality of IntelliJ D plugin can be enhanced with language servers for D. For functionality Dls provides have a look here: [Dls](https://github.com/d-language-server/dls).
 
Install plugin "LSP Support" from IntelliJ marketplace.

Install Dls using this command:

```bash
dub fetch dls
dub run dls:bootstrap
```

The second command will output the path to the executable you have to set in settings of plugin "LSP Support".
In settings "Languages & Frameworks -> Language Server Protocol -> Server Definitions" add an entry "Executable" with extension "d" and the path which you got from Dls.

In settings "Languages & Frameworks -> Language Server Protocol -> Timeouts" set "Init" value to "60000".