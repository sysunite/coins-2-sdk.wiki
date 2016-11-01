To use code from the coins api (either jar or dll) the following things should be taken in account.

##Set the right temp folder
By default the api code uses the following folder to store a number of temporary files: 
```bash
/tmp/
```
To change this default folder, for example when the code will be executed on a windows machine, set this default folder to something different. Please call this line of code before instantiating any CoinsContainer.
```java
FileManager.DEFAULT_TEMP_FOLDER = "C:\tmp\";
```
##Call cleanup function on closing the application
To make the application flush all the temporarily created files, call this function before closing your application.
```java
FileManager.destroyAll();
```

If you want the FileManager to remove more folders at closedown you can register those with this static function:
```java
FileManager.foldersToCleanup.add("C:\tmp\roaming_attachments");
```
##Strict checking of container content
If you want the api to throw an InvalidContainerFileException any time a container file is openend that is missing some of the basic folders and files a container should have, set this static field to true:
```java
JenaCoinsContainer.STRICT = true;
```