The `baleen-javadoc` project requires `tools.jar` from the JDK to build, but this is not available via a standard Maven repository. To fix this, run the following Maven command (using the correct path to tools.jar, which will be in your JDK lib directory).

    mvn install:install-file -DgroupId=jdk.tools -DartifactId=jdk.tools -Dpackaging=jar -Dversion=1.8 -Dfile=lib/tools.jar -DgeneratePom=true

Mac users, be aware that you might need to replace `lib/tools.jar` with `Classes/classes.jar`