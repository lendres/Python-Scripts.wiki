# Usage
The usage and arguments needed are commented at the top of each script.  Use the `-h` command line argument to print the usage.  E.g.: `createenv -h`

Some general information items are:
- Environments will be created inside `envs` directory
- Activate is a convenient way to run the `envs/<name>/scripts/activate.bat` file.
- Deleting an environment just deletes the whole `envs/<name>` directory.
- Creating an environment corresponds to running `python -m venv envs/<name>` from the correct Python version.
- To deactivate an environment in the terminal, run `deactivate` in the usual manner.