# Initialization
Well, let's get started. First, let's initialize our manager:
### Kotlin
```kotlin
val manager = ProjectsManager("../.sketchware")
// or if you want change default directories paths:
val manager = ProjectsManager {
      myscPath = "../.sketchware/myScPath"
      ..
}
```
### Java
```java
ProjectsManager manager = ProjectsManager("../.sketchware");
// or if you want change default directories paths:
val manager = ProjectsManager(SketchwareConfig(new File(_myscFilePath_), ..))
```
## Get list of projects
### Kotlin
```kotlin
val list = manager.projects
```
### Java
```java
List<SketchwareProject> list = manager.getProjects();
```
Also check the next tutorial - [How to get, create, delete, modify project](https://github.com/justneon33/Sketchware-Project-Manager/wiki/Project-management).