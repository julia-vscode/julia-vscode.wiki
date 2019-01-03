To set the maximum number of threads available to Julia REPL in `vscode` through [JULIA_NUM_THREADS](https://docs.julialang.org/en/v1/manual/environment-variables/index.html#JULIA_NUM_THREADS-1) environment variable,

In `vscode`,
* Go to `Settings` with `File`->`Preferences`->`Settings` menu or `Preferences: Open Settings` command
* Search for `terminal.integrated.env`
* From the results, click `Edit in settings.json` that stands under the one for your operating system (i.e. `terminal.integrated.env.linux` for Linux)
* Click the pencil icon that appears next to the setting we want to change and then to the popup menu item (`Copy to Settings`) to edit the setting
* Insert `"JULIA_NUM_THREADS": "<num_threads>",` between the braces where `<num_threads>` is the maximum number of threads you want to be available to Julia REPL, which will make the setting for 8 threads looks like
```
...
"terminal.integrated.env.<your_os>": {
        "JULIA_NUM_THREADS": "8",
    },
...
```
* Save the user settings with `File->Save` or with <kbd>Ctrl</kbd>+<kbd>S</kbd>
* Start Julia REPL
* To verify the setting, please use `Threads.nthreads()` method which will return the number of threads.

Note that other environment variables for Julia REPL in `vscode`, if you need any, can be set in the same manner.


