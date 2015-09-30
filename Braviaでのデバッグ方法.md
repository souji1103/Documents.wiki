USBポートに繋いでも反応しないので同一ネットワークに存在させた状態で以下の操作をする
```
C:\Users\souji1103\AppData\Local\Android\sdk\platform-tools>SET ADBHOST=172.20.10.9

C:\Users\souji1103\AppData\Local\Android\sdk\platform-tools>adb kill-server

C:\Users\souji1103\AppData\Local\Android\sdk\platform-tools>adb start-server
* daemon not running. starting it now on port 5037 *
* daemon started successfully *
```

PCの状態を元に戻す場合にはADBHOSTを消してやる
```
C:\Users\souji1103\AppData\Local\Android\sdk\platform-tools>SET ADBHOST=

C:\Users\souji1103\AppData\Local\Android\sdk\platform-tools>adb kill-server

C:\Users\souji1103\AppData\Local\Android\sdk\platform-tools>adb start-server
```