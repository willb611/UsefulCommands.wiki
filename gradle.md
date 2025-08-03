# Adjust gradle JVM to use on the fly
```
./gradlew compileJava -Dorg.gradle.java.home="C:\Program Files\Java\jdk-21"
```
Obviously replace the file path with a real one.

## Adjust Gradle JVM permanently 
You can make this permanent by adding the property to the `gradle.properties` file, i.e.
```
org.gradle.java.home="C:\Program Files\Java\jdk-21"
```

# Terminate Gradle instances 
Terminate Gradle instances while in a project which has the Gradle wrapper.

`./gradlew --stop`

Alternatively from within a location which does not have the Gradle wrapper:

`gradle --stop`


# Gradle - Java toolchains found
## Fix gradle toolchains not being found
Inside `gradle.properties` file (either in home or project directory), add:
```
org.gradle.java.installations.paths="$PATH_1","$PATH_2",etc
```

For real example, it could be something like:
```
org.gradle.java.installations.paths="C:\Program Files\Java\jdk-17","C:\Program Files\Java\jdk-21","C:\Program Files\OpenLogic\jdk-8"
```
### Fixing toolchains in Windows
You can add toolchains in Windows by adding entries in the registry (at your own risk!). Under `Computer\HKEY_LOCAL_MACHINE\SOFTWARE\JavaSoft\JDK`

E.g. create property if it doesn't exist:
```
Computer\HKEY_LOCAL_MACHINE\SOFTWARE\JavaSoft\JDK\21.0.1
```
Then add String value `JavaHome` and modify the value to the installation, e.g. `C:\Program Files\Java\jdk-21`


## Check java toolchains found
```
./gradlew -q javaToolchains
```
# Project specific
## Debug gradle dependencies for a project
```
./gradlew dependencies --info
```

## Check sources of specific module (e.g. spring-boot)
https://docs.gradle.org/current/userguide/viewing_debugging_dependencies.html#sec:identifying-reason-dependency-selection
```
./gradlew -q dependencyInsight --dependency spring-boot
```


