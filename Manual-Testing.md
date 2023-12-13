Although we aim to have automated tests in place wherever possible there's a lot of functionality that simply cannot be covered by unit tests. When making changes to the project it's worth ensuring that core features of the plugin continue to work as intended. 

# Test Scenarios

## Creating & Opening projects

All of the following should work either with a D compiler (and dub) already configured or by the plugin directing the user to configure them. When testing opening existing projects it's worth removing the `.idea/` directory and/or the `*.iml` file in the project directory.

* Create new D project (D Application)
* Create new D project (D Application with DUB)
* Open an existing dub project by selecting dub.json file
* Open an existing dub project by selecting dub.sdl file
* Open an existing dub project by directory containing a dub.json file
* Open an existing dub project by directory containing a dub.sdl file

After creating/opening a project Intellij should index the project and any related sources (this should include phobos sources).

![image](https://github.com/intellij-dlanguage/intellij-dlanguage/assets/870567/09137d8d-29f8-46e4-ac6e-d657a4a7fbed)

* The project view should have the 'source' (or 'src') directory marked as a Sources Root.
* The project view should have marked any `*.d` files within the Sources Root as being D code (there should be an icon to the left of each file).
* The project view should have the compiler listed under External Libraries (dub projects should also list dub dependencies)
* There should automatically be a run configuration to build the project (either with compiler or dub)
* If it's a dub project then the dub tool window (right-hand side of IDE) should be visible and enabled (populated after indexing completes)

![Dub Tool Window](https://github.com/intellij-dlanguage/intellij-dlanguage/assets/870567/aff1cd15-6959-42af-90cf-b6febbfa1987)

A run configuration for running `dub build`:

![Run Configuration](https://github.com/intellij-dlanguage/intellij-dlanguage/assets/870567/daf35c02-2b78-4524-9523-ae2a91c64066)

## D source code within the editor

Presuming the IDE is detecting the code as D language, syntax highlighting should work and you should be able to go to the definition of functions either within your code or code imported from another module:

![image](https://github.com/intellij-dlanguage/intellij-dlanguage/assets/870567/d1476775-0641-4435-87fd-1d47cfbec10a)

You should also be able to do this for import statements (clicking on this import will open the related source file):

![image](https://github.com/intellij-dlanguage/intellij-dlanguage/assets/870567/fbed5907-26a7-4b62-9c8f-6b54e5bab222)

## Dunit Test Runner

Currently we only support [d-unit](https://code.dlang.org/packages/d-unit) ([linkrope/dunit](https://github.com/linkrope/dunit), See [issue #431](https://github.com/intellij-dlanguage/intellij-dlanguage/issues/431)).

Note there is also "dunit" ([nomad-software/dunit](https://github.com/nomad-software/dunit))

If it's a dub project with d-unit in the dependencies then it should be possible to create a 'dUnit Unit Tests' run configuration.

**todo: get this working again and document**

## Debugger Support

**todo**