### Mac / Unix

* Download the latest [coins-cli.jar](https://github.com/sysunite/coins-2-sdk/releases/tag/v1.1.501) and place it in a folder like /opt/coins/coins-cli.jar.

* Create the following file: /usr/local/bin/coins-cli
```bash
#!/usr/bin/env bash
java -Xmx12g -jar /opt/coins/coins-cli.jar "$@"
```

* Try if the tool is available in the console:

![coins-cli in the mac console](https://github.com/sysunite/coins-2-sdk/blob/master/doc/coins-cli_mac.png)

### Windows

* Preferably use the jar mentioned above ([coins-cli.jar](https://github.com/sysunite/coins-2-sdk/releases/tag/v1.1.501)), store it in a folder like C:\Program Files\coins-2-sdk\ and create a bat-file with something similar to
```bat
java -Xmx12g -jar "C:\Program Files\coins-2-sdk\coins-cli.jar" "%*"
```
* Add the path of the location of the bat file to the path.

#### or

* Download the latest [coins-cli.exe](https://github.com/sysunite/coins-2-sdk/releases/tag/v1.1.501) and place it in a folder like C:\Program Files\coins-2-sdk\coins-cli.exe.

* Copy the [relevant ikvm dlls](https://github.com/sysunite/coins-2-sdk/wiki/DLL-dependencies) to the same folder.

* Add the location of the executable to the path.

#### and try

* Try if the tool is available in the command window:

![coins-cli in the win console](https://github.com/sysunite/coins-2-sdk/blob/master/doc/coins-cli_win.png)