# Install Python
Go to [python.org](https://www.python.org/) and download the installers for the Python versions you require.

# Setup the Directory Structure
Below, we will refer to the Python installation directory as `<pythondir>`.
1. Locate your Python folder.  By default, it is located in: `%localappdata%\Programs\Python`
1. Inside you will have one or more Python versions installed (the exact Python versions will depend on the ones you have installed from [python.org](https://www.python.org/)).  Also, add `envs` and `scripts` directories (if they do not exist).  You should have something similar to:
```
<pythondir>\envs
<pythondir>\Python310
<pythondir>\Python311
<pythondir>\Python312
<pythondir>\scripts
```

# Install Scripts
- Clone this repository into the `<pythondir>\scripts` directory.  E.g., the `activateenv.bat` file will be located at `%localappdata%\Programs\Python\scripts\src\activateenv.bat` if `<pythondir>` is `%localappdata%\Programs\Python`.
