# robot-config

Configuration files are used to control the behaviour of some generic components of the director, but their main use is to define settings for custom configuration of the UI and other components for displaying and operating a specific robot.

Robot configuration files are passed to director with the `--robot-config` argument, one per robot to display.

## `robotModel`

The `robotModel` top level key should be used to specify the type of the robot that this configuration applies to. Inside director, this key will be checked in various places to determine the configuration of components to suit a specific robot. This requires writing some code if your robot requires some more specific setup.

## `robotName`

Self explanatory. Used extensively in the system to distinguish between different robots. For example, some of the perception components will store their camera objects in a dictionary with keys being the robot name.

This must be unique, and the uniqueness is enforced when the configuration files are read by `drcargs.py`. If you have two identical robots, and only want to use a single configuration file for both, you can pass the same configuration file twice, but must provide an additional argument to each which will override the name given in the file.

```
--robot-config anymal.yaml anymal1 --robot-config anymal.yaml anymal2
```