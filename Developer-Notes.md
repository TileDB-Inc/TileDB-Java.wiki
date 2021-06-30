# Tests

To run the tests use:

`./gradlew test`

  To run a specific test or subset of tests, use gradle's [filtering support](https://docs.gradle.org/current/userguide/java_testing.html#test_filtering), for example:

  ```
  ./gradlew test --tests "*ArrayTest*"
  ```

# Format
 
To auto-format the Java source code run:

`./gradlew format`

to check Java source code formatting:

`./gradlew checkFormat`


# Generate JNI bindings for TileDB C-API

## Dependencies

* Swig (>=3.0)

For OSX swig is available using `brew install swig`

Installation instructions for other operating systems can be found here:
http://www.swig.org/Doc3.0/Preface.html#Preface_installation

## Genrate bindings

1) Set the ENV variable `TILEDB_HOME` to the install location of TileDB.

2) Generate the JNI code using

`env TILEDB_HOME=/path/to/TileDB/dist ./gradlew generateJNI`
