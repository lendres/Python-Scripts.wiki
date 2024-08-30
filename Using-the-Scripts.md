# Introduction
If you have never worked with environments before, it is recommended that you read up on their usage before attempting to use these scripts.

# General Information on the Scripts
- The usage and arguments needed are commented at the top of each script.  Use the `-h` command line argument to print the usage.  E.g.: `createenv -h`

# Scripts
## Creating and Removing Environments
To create a new environment use:
```batch
CREATEENV [arg1] [arg2]
    arg1 : name of the environment
    arg2 : Python version (e.g. 311, 312)
```
To remove an environment use:
```batch
DELETEENV [arg1]
    arg1 : name of the environment
```
- Environments will be created inside `envs` directory
- Creating an environment corresponds to running `python -m venv envs/<name>` from the correct Python version.
- Deleting an environment just deletes the whole `envs/<name>` directory.


## Activate and Deactivate
To activate an environment use:
```batch
ACTIVATEENV [arg1]
    arg1 : name of the environment
```
To deactivate an environment use:
```batch
DEACTIVATE
```
- Activate is a convenient way to run the `envs/<name>/scripts/activate.bat` file.
- To deactivate an environment in the terminal, run `deactivate` in the usual manner.  There isn't a script for `deactivate`, it is the built in command.

## Listing/Interrogating
To list the environments use:
```batch
LISTENVS
```
- This lists the directories in the `envs` folder.

To list the Python versions use:
```batch
LISTPYTHONVERSIONS
```
- The output is the versions you use for `arg2` of `CREATEENV`.

## Additional
To launch a command prompt use:
```batch
OPENCOMMANDPROMPT
```
- The primary use case of this batch file is to double click on it from file explorer.  This will open a command prompt with the current directory set to the directory the file is located in.