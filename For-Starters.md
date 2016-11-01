To use code from the coins api (either jar or dll) the following things should be taken in account.

##Set the right temp folder
```java
yo
```
##Call cleanup function on closing the application
```java
yo
```
##Strict checking of container content
If you want the api to throw an InvalidContainerFileException any time a container file is openend that is missing some of the basic folders and files a container should have, set this static field to true:
```java
JenaCoinsContainer.STRICT = true;
```