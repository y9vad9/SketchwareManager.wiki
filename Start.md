# Start
Before we start, I want to say that the library must have access to the file system.<br>
Well, let's get started. First, let's initialize our manager:
### Kotlin
```kotlin
val manager = ProjectsManager(SketchwareDirs(myScFolder, myScListFolder, bakFolder, dataFolder, resourcesFolder))
```
### Java
```java
ProjectsManager manager = ProjectsManager(SketchwareDirs(myScFolder, myScListFolder, bakFolder, dataFolder, resourcesFolder));
```
Where **myScFolder**, **myScListFolder**, **bakFolder**, **dataFolder**, **resourcesFolder** is base directories in Sketchware Folder.
## Get list of projects
### Kotlin
```kotlin
val list = manager.projects
```
### Java
```java
List<SketchwareProject> list = manager.getProjects();
```
Check next tutorial - [How to get, create, delete, modify project](https://github.com/justneon33/Sketchware-Project-Manager/wiki/Project-change).