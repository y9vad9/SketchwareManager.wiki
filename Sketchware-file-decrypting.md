# File decryption
If you did not find the proper functionality in the library and you need to find out some information from the file (which is encrypted), you can use the standard ProjectFileDecryptor class:
## Decrypt file example:
### Kotlin
```kotlin
fun main() {
    val projectLibraryBytes = ProjectFileDecryptor.decrypt("$swBasePath/data/$projectId/library") // give decrypted info in bytes
    // let's transform it to string
    val libraryFileString = String(projectLibraryBytes)
}
```
### Java
```java
public static void main() {
    // decrypt file by file path
    byte[] bytes = ProjectFileDecryptor.INSTANCE.decrypt(
           swBasePath.concat("/data/").concat(String.valueOf(projectId)).concat("/library")
    ); // return bytearray
    // bytearray to string
    String value = new String(bytes);
    ..
}
```
## Encrypt information example:
### Kotlin
```kotlin
fun main() {
    val text = ".." // something there
    val encryptedBytes = ProjectFileDecryptor.encrypt(text)
    File("$swBasePath/data/$projectId/library").writeBytes(encryptedBytes)
}
```
### Java
```java
public static void main(ArrayList<String> args) {
    // decrypt file by file path
    String text = "some text there..";
    byte[] bytes = ProjectFileDecryptor.INSTANCE.encrypt(text); // there encrypted byte array
    // write it to your file
        ..
}
```