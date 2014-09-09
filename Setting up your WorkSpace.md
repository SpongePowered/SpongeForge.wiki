# Setting up your WorkSpace

## Before you start make sure you have:
* [Java JDK installed](http://www.oracle.com/technetwork/java/javase/downloads/index.html). Java 6 is recommended but not required for compilation. 
* [Eclipse](http://www.eclipse.org/downloads/packages/eclipse-standard-44/lunar) or [Idea](http://www.jetbrains.com/idea/download/) installed.
* Git installed. If you aren't familiar with git I recommend using [SourceTree](http://www.sourcetreeapp.com/).

## Getting Started:

1. [Fork](https://help.github.com/articles/fork-a-repo) the Repo.
2. Clone the mod from **YOUR** forked repo using `git clone https://github.com/<YOUR USERNAME>/Spongeonge`
3. Init the submodules using `git submodule update --init --recursive`
4. Setup the workspace using `gradlew setupDecompWorkspace`

## Using Eclipse
1. Do `gradlew eclipse`
2. Startup Eclipse using your repo folder as workspace
3. add the following VM parameters for server run configuration: `-fml.coreMods.load=org.spongepowered.mod.SpongeCoremod`
![Eclipse](http://puu.sh/brNgg/031d520d0f.png)

## Using Idea
1. Do `gradlew idea`
2. Start up Idea and Open the project
3. add the following VM parameters for server run configuration: `-fml.coreMods.load=org.spongepowered.mod.SpongeCoremod`
![idea](http://puu.sh/brNkV/841b252ce7.png)

## FAQ
1. Where do I type 'command'?
* For windows do: SHIFT + RIGHTCLICK in to your repo folder and select "open CMD here".
* For Linux and Mac: Open Terminal type `cd /your/workspacefolder` and type these commands their (not use `./gradlew` instead of `gradlew`)