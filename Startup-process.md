## Starting director

To start director, the `director` executable is called. It takes the following arguments:

* `startup`: A python file to call after the director startup has completed. It is called using python's `execFile` function. Note that it is possible to add any number of files to this argument, e.g. `--startup script1.py script2.py`, they will be executed in order passed.
* `robot-config`: This is a yaml file which can be used to configure UI components, and also the configuration of the robots to be displayed. Multiple robot configurations can be passed in order to display several robots. See [here](https://github.com/ori-drs/director/wiki/Configuration-files#director-config) for more detail.

In a roslaunch file, it can be called with

```xml
<node pkg="director" type="director" name="director" output="screen"
    args="--startup $(find director_drs)/src/director_drs/runstartup.py
    -c $(find director_drs)/config/$(arg anymal_folder)/robot.cfg
    --director-config $(arg director_config)"/>
```

## The internal process

The `director` executable is compiled from `main.cpp` in `director/src/app`. 

- The python side of director is started by a singleshot timer at https://github.com/ori-drs/director/blob/master/src/app/ddMainWindow.cpp#L62,

- which calls startup() https://github.com/ori-drs/director/blob/8f47e51ad0f08b934e2f458d0654a2b736d426c2/src/app/ddMainWindow.cpp#L210

- which calls the executefile function of ctkAbstractPythonManager. This constructs a string which has some error handling stuff added but which essentially calls python's execfile on the file at the path provided. https://github.com/ori-drs/ctkPythonConsole/blob/master/src/ctkAbstractPythonManager.cpp#L267.

- which calls the executestring function of the same class https://github.com/ori-drs/ctkPythonConsole/blob/master/src/ctkAbstractPythonManager.cpp#L245
- which then calls the evalscript function of https://github.com/MeVisLab/pythonqt/blob/642b73ee75d479c9866038e91895501348dcb4bf/src/PythonQt.cpp#L940.
- That function calls the `PyRun_String` function of the python high-level
  c++ interface. https://docs.python.org/3.5/c-api/veryhigh.html#c.PyRun_StringFlags
- Note that the file actually called by this process is installed in `catkin_ws/devel/.private/director/lib/python2.7/site-packages/director/startup.py` not the one that you have in the src directory

Once that process is done, `startup.py` runs. It is here that arguments are checked by the [drcargs.py](https://github.com/ori-drs/director/blob/master/src/python/director/drcargs.py) file.

The robot components are created by calling `robotsystem.create(view)`.

After additional setup of components, the scripts that were passed as arguments with `--startup` are called with

```python
for scriptArgs in drcargs.args().scripts:
    execfile(scriptArgs[0])
```