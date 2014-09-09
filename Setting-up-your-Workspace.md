This page helps you setting up your local workspace to start developing for (or with) sponge.

## Before you start make sure you have these installed:
* [Java JDK installed](http://www.oracle.com/technetwork/java/javase/downloads/index.html). Java 6 is recommended but not required for compilation. 
* [Eclipse](http://www.eclipse.org/downloads/packages/eclipse-standard-44/lunar) or [Idea](http://www.jetbrains.com/idea/download/) installed.
* Git installed. If you aren't familiar with git I recommend using [SourceTree](http://www.sourcetreeapp.com/).

## Getting Started:

1. [Fork](https://help.github.com/articles/fork-a-repo) the repo.
2. Clone the mod from **YOUR** forked repo using `git clone https://github.com/<YOUR USERNAME>/Sponge`
3. Init the submodules using `git submodule update --init --recursive`
4. Setup the workspace using `gradlew setupDecompWorkspace`

## Using Eclipse
1. Do `gradlew eclipse`
2. Startup Eclipse using your repo folder as workspace
3. Add the following VM parameters to the server run configuration: `-Dfml.coreMods.load=org.spongepowered.mod.SpongeCoremod`
![Eclipse](http://puu.sh/brNgg/031d520d0f.png)

## Using Idea
1. Do `gradlew idea`
2. Start up Idea and Open the project
3. Add the following VM parameters to the server run configuration: `-Dfml.coreMods.load=org.spongepowered.mod.SpongeCoremod`
![idea](http://puu.sh/brNkV/841b252ce7.png)

## FAQ
1. Where do I type the 'command'?

* For windows: SHIFT + RIGHTCLICK in your repo folder and select "Open CMD here".
* For Linux and Mac: Open Terminal (Located in /Applications/Utilities in Mac) type `cd /your/workspacefolder` and type these commands their (Note: use `./gradlew` instead of `gradlew`)
* On Mac, you can also open Terminal and type in `cd ` (MIND THE SPACE!!!), and open the workspace folder in Finder, and drag the folder icon next to the title into the Terminal then hit enter.