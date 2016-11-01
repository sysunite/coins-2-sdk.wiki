The validation process can be triggered using the [coins-cli tool](https://github.com/sysunite/coins-2-sdk/wiki/coins-cli-validate), but it can also be called from a Java or dotNET project.

Please first read the [For Starters](https://github.com/sysunite/coins-2-sdk/wiki/For-Starters)

##Example
```java
JenaCoinsContainer container = new JenaCoinsContainer(...)
Validator validator = new Validator(container, profileName);
// generate html
validator.validate(reportFile, Validator.GENERATE_HTML);
// generate xml
validator.validate(reportFile, Validator.GENERATE_XML);
// generate html and xml
validator.validate(reportFile, Validator.GENERATE_BOTH);
```