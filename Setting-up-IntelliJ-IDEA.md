TileDB-Java uses [gradle](https://gradle.org/) as a build tool. [IntelliJ IDEA](https://www.jetbrains.com/idea/) is a powerful IDE that can be used to write and test Java code. IntelliJ also supports gradle projects. 

The purpose of this guide is to show how to set up IntelliJ for TileDB-Java:

**NOTE FOR OSX USERS**: 

IntelliJ / Gradle will not pickup the terminal `PATH` by default, which can cause issues with finding homebrew installed binaries (ex. `cmake`).  For IntelliJ / Gradle to pickup the default terminal path, launch IntelliJ from the terminal:

    open -a 'IntelliJ IDEA'

## Import TileDB-Java project 

1. [Download IntelliJ](https://www.jetbrains.com/idea/download)
2. Clone TileDB-Java using `git clone https://github.com/TileDB-Inc/TileDB-Java.git`
3. If no project is currently opened in IntelliJ IDEA, click Import Project on the welcome screen. Otherwise, select File | New | Project from Existing Sources from the main menu. Note that you can also select File | Open from the main menu and choose the build.gradle file found inside TileDB-Java directory. 
4. In the dialog that opens, make sure that the directory points to TileDB-Java and the JVM is >=1.8 and click OK. 
5. In the next dialog gradle should show you the project modules (tiledb-java, :java-api). Tick both and click OK.

At this point you should be able to browse and modify TileDB-Java from your IntelliJ. 

## Run the examples or tests using command line

Please follow our [build instructions](https://github.com/TileDB-Inc/TileDB-Java/blob/master/README.md).

## Run the examples or tests from IntelliJ 

1. Build the native library using `./gradlew assemble`
2. Go to Run | Run... | Edit Configurations and add `-Djava.library.path="build"` to VM options. 

