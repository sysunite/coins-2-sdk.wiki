### Mac / Unix

* Download the latest [coins-cli.jar](https://github.com/sysunite/coins-2-sdk/releases/tag/v1.1.501) and place it in a folder like /opt/coins/coins-cli.jar.

* Create the following file: /usr/local/bin/coins-cli
```
#!/usr/bin/env bash
java -Xmx12g -jar /opt/coins/coins-cli.jar "$@"
```

* Try if the tool is available in the console:

![coins-cli in the mac console](https://github.com/sysunite/coins-2-sdk/blob/master/doc/coins-cli_mac.png)

### Windows

* Download the latest [coins-cli.exe](https://github.com/sysunite/coins-2-sdk/tree/master/dist/sdk/dll) and place it in a folder like C:\coins\coins-cli.exe.

* Copy the [relevant ikvm dlls](https://github.com/sysunite/coins-2-sdk/wiki/DLL-dependencies) to the same folder.

* Add the C:\coins\ folder to the path.

* Try if the tool is available in the command window:

![coins-cli in the win console](https://github.com/sysunite/coins-2-sdk/blob/master/doc/coins-cli_win.png)