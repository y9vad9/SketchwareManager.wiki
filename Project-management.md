# Project management
You can delete, modify, etc. projects of your choice.<br>
First, of all, let's get the project from our filesystem:
### Get list of projects
#### Kotlin
```kotlin
val project = projectManager.projects[0]
```
#### Java
```java
SketchwareProject project = projectManager.getProjects().get(0);
```
### Get project by id
#### Kotlin
```kotlin
val project = projectManager.getById(602) // 602 is example number
```
#### Java
```java
SketchwareProject project = projectManager.getById(602) // 602 is example number;
```
After it we can for example, delete project:
```kotlin
project.delete()
```
Or modify it:
#### Kotlin
```kotlin
project.edit(SketchwareProjectBaseInfo.copy(scId = newId))
```
#### Java
```java
project.edit(SketchwareProjectBaseInfo(newId, args..));
```
Where **newId** is new Sketchware Project id.
You also can call:
#### In kotlin
```kotlin
val newId = manager.nextFreeId
```
```java
int newId = manager.getNextFreeId();
```
It will automatically check ids in ../mysc/list folder.<br><br>
By the way you can copy project with new id:
#### Kotlin
```kotlin
project.copy(manager.nextFreeId, SketchwareConfig(myScFolder, myScProjectFile, bakFolder, dataFolder, SketchwareResourcesPaths(args..))
```
#### Java
```java
project.copy(manager.getNextFreeId(), SketchwareConfig(myScFolder, myScProjectFile, bakFolder, dataFolder, SketchwareResourcesPaths(args..)));
```
Where **myScProjectFile** is project info file (_../.sketchware/mysc/list/602/project_ for example).