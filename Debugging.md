## C++

If launching with ROS, just use `launch-prefix="gdb --args"` as one of the node parameters.

## Python

Trying to get to the python code through `pdb` doesn't work for some reason. The program stops but pdb cannot be seen and the commandline freezes. Might be because the python output is being redirected somewhere. There are several results with `ag pythonstdout`, not sure if these are directly related or not.

Looks like there is a flag to redirect stdout at https://github.com/MeVisLab/pythonqt/blob/642b73ee75d479c9866038e91895501348dcb4bf/src/PythonQt.h#L177. Tried changing the flag by calling `setInitializationFlags` at line 21 of main.cpp but that doesn't work because it's already been initialized so the flags can't be changed any more.