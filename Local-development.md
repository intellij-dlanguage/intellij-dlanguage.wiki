This project has a fairly large codebase and has been separated into multiple sub-projects to improve separation as it's evolved. Initially it was a single monolithic project with no build tool to aid development. At some point during its development Jetbrains released a Gradle plugin for developing Intellij plugins so we adopted Gradle as a build tool and around the same time started using Kotlin as the preferred language. Over the years, as additional functionality has been added, some features (such as SDLang support) made sense to be added as an independent sub-project. Initially it can take a little time to find your way around the code. Being aware of how the project got to it's current structure will help make sense of things. 

We welcome new contributions. I recommend reaching out for help if you want to start working on the project. Some experience of working with Java/Kotlin is beneficial (if not a prerequisite, it's highly recommended) and familiarity with Gradle is also helpful. 

If you're reading this, we can assume that your are considering contributing and have already worked on Java/Kotlin based projects before and have used build tools such as Ant, Maven, Gradle before.

## Hardware

Use a fairly modern machine with plenty of disk space and RAM. 16GB of RAM and a mult-core cpu should be fine, using older machines can be tedious (I'd been using a 15 year old laptop until recently).

## Building locally

The only prerequisite you need to have installed is a JDK (21 at the time of writing) and a recent installation of the dmd compiler (used for code generation). We use the Gradle Wrapper script so the correct Gradle version will be downloaded and setup automatically for you. Simply clone the repo and run `./gradlew runIde` for Gradle to build the project and run it against a sandbox Intellij instance (note that you'll need enough disk space to have gradle download Intellij instances, over time these will build up especially if testing against different IDE versions). 

You could also specify a particular IDE version using the following syntax: `./gradlew runIde -PideaVersion=2026.1`

As you'll probably be running your own Intellij along with the sandboxed Intellij that boots up whilst developing, you'll be using a reasonable amount of RAM. Don't expect to do this on an old low-spec machine. 

## Branching strategy

We're loosely doing Git Flow but only in the sense that we branch off `develop` to work on features/fixes and then make pull requests back in to the develop branch, then when we're ready to release all changes since the last release are merged in to master at which point a tag is created which will result in a release build which is published to Jetbrains.

Ideally branches should be named with `feature/` or `bugfix/` prefixes but this isn't enforced. 

## Pull requests

When it comes to pull requests, these should be focused to a specific goal. The smaller the PR, the more likely it's going to be reviewed and potentially merged quickly. There are times when a change cannot be done without a lot of files being modified, especially when it comes to parser changes. However, this is not generally the case and making PR's which needlessly change many unrelated bits of code is likely to result in the PR not being merged. Additionally, consider how your changes should be tested. There are some things that are hard to cover with unit tests, such as integration with command line tools, but there's generally a way to test most things so pull requests should contain appropriate unit tests.

If your changes are related to the UI, please also include screenshots (or animated gif) of what's changed. With clear description/instructions of how to make test the new functionality. Documentation is very important and has been overlooked at times. Moving forward all new or overhauled features will need to have relevant documentation.

# Common Issues

### I've pulled changes and now cannot build the project. 

From time to time changes to the lexer/parser code may have changed the compatibility of generated code that you have locally. Running `./gradlew clean` should resolve this or you could delete local directories related to generated code and rebuild the project:

```
rm -Rf ./gen
rm -Rf ./dlang/psi-api/gen
rm -Rf ./dlang/psi-impl/gen
```