The Anno State Machine libraries are available on [jcenter](https://bintray.com/bintray/jcenter?filterByPkgName=anno-state-machine). The following snippets show the dependency declaration in **gradle**. The libraries can be used in other builds ( such as maven ) as well. Take a look at the package in [jcenter](https://bintray.com/bintray/jcenter?filterByPkgName=anno-state-machine) for more information.

Make sure that you add jcenter as a repository if you do not work in Android Studio (which does it by default).

# anno-state-machine
The base library that is platform independent and contains pure Java code.
```gradle
implementation 'com.jayway.annostatemachine:anno-state-machine:1.2.2'
annotationProcessor 'com.jayway.annostatemachine:anno-state-machine-processor:1.2.2'
```
Follow the instructions [here](https://github.com/requery/requery/wiki/Gradle-&-Annotation-processing) to set up annotation processing for pure java projects with gradle.
# anno-state-machine-android
An Android specific library that adds helper classes to the **anno-state-machine** library.
```gradle
implementation 'com.jayway.annostatemachine:anno-state-machine-android:1.2.2'
```
