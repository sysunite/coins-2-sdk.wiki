To validate the content of a .ccr file run the validator. Both a readable .html file can be generated or an .xml file to process automatically.

Run this command to see all the options
```bash
coins-cli validate -h
```

##Validation steps
* First, the validator will check if a container file meets the requirements for the file content. If some folders or files are missing, no report is generated.
* Second, if the first check succeeded, a report is generated. This can either be a human readable html-file, an xml-file or both.

For tracing what the validator does precisely, read the coins-cli.log file.