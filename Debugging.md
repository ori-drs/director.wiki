## C++

If launching with ROS, just use `launch-prefix="gdb --args"` as one of the node parameters.

With vscode, the debugging process can be made more pleasant using a debug config which looks something like

```
        {
            "name": "anymal sim director debug",
            "type": "cppdbg",
            "request": "launch",
            "program": "/home/michal/robots/drs_space/catkin_ws/devel/.private/director/lib/director/director",
            "args": ["--startup", "/home/michal/robots/drs_space/drs/director_drs/src/director_drs/runstartup.py", "--robot-config", "/home/michal/robots/drs_space/drs/director_drs/config/anymal_sim/director_config.yaml"],
            "stopAtEntry": false,
            "cwd": "${workspaceFolder}",
            "environment": [],
            "externalConsole": false,
            "MIMode": "gdb",
            "setupCommands": [
                {
                    "description": "Enable pretty-printing for gdb",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                }
            ]
        },
```

In order for this configuration to work correctly, you may need to source your catkin workspace in the "Terminal" tab at the bottom, where you will see the output of the command.

## Python

Trying to get to the python code through `pdb` doesn't work for some reason. The program stops but pdb cannot be seen and the commandline freezes. Might be because the python output is being redirected somewhere. There are several results with `ag pythonstdout`, not sure if these are directly related or not.

Looks like there is a flag to redirect stdout at https://github.com/MeVisLab/pythonqt/blob/642b73ee75d479c9866038e91895501348dcb4bf/src/PythonQt.h#L177. Tried changing the flag by calling `setInitializationFlags` at line 21 of main.cpp but that doesn't work because it's already been initialized so the flags can't be changed any more.