# Setup
1. Install the Visual Code Chrome Extension
2. Create a Chrome Launch configuration in .vscode/launch.json like the following:
```json
       {
            "type": "chrome",
            "request": "launch",
            "name": "Launch Chrome with remote debug on port 9223",
            "url": "http://localhost:3000",
            "webRoot": "${workspaceRoot}",
            "port": 9223
        }
```
**Objective:** Start Chrome with remote debugging enabled.
You may be tempted to set the `port` equal to the Node server listening port, but it's actually the Chrome remote debug port!
The `url` must be the same as the actual URL to your web app under test.

Alternatively you can manually launch chrome as follows:
```
C:\Users\thiles>"C:\Program Files (x86)\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9223 --user-data-dir=c:\data\chrome-debug http://localhost:3000
```

3. Create a Chrome `attach` configuration in .vscode/launch.json like the following:
```json
        {
            "type": "chrome",
            "request": "attach",
            "name": "Attach to Chrome debug port 9223",
            "port": 9223,
            "webRoot": "${workspaceRoot}"
        }
```

# Debug
1. Start your web server application and confirm it is serving your application correctly at the url configured in the launch configuration.

2. Execute the `Launch Chrome with remote debug on port 9223` configuration
This should open a new Chrome window with remote debug enabled on port 9223.

3. Execute the `Attach to Chrome debug port 9223` configuration
This should attach the Visual Studio code Chrome debug extension to the running Chrome remote debug interface.