# Option 1

To upgrade to the latest version inorder to enable new features/bug fixes before the next release:
1. Make sure you have `git` installed.
2. Find your `julia-vscode` install directory. On linux this is found in `~/.vscode/extensions` and should be similarly located on Mac/Windows. Enter the directory.
3. Update the `julia-vscode` plugin by running `git pull`
4. Update the `LanguageServer` Julia package by `cd scripts/languageserver/packages/LanguageServer` then `git pull`.
5. Update the `CSTParser` Julia package by `cd ../CSTParser` then `git pull`.
6. Restart `vscode`.

Note that the `master` versions of `julia-vscode` may be less/more stable than the latest release.

# Option 2

This explains how you can always use the latest ``master`` version of the extension.
1. Make sure you have uninstalled the julia VS Code extension.
2. Clone the repository with ``git clone --recursive https://github.com/JuliaEditorSupport/julia-vscode.git`` in the folder `~/.vscode/extensions`.
3. Change into the ``julia-vscode`` folder.
4. Execute ``npm install``.
5. Execute ``npm run vscode:prepublish``.

Whenever you want to update to the latest version of the extension, you need to execute the following commands:
1. ``git pull``.
2. ``git submodule init``.
3. ``git submodule update``.
4. ``npm install``.
5. ``npm run vscode:prepublish``.

# Option 3

This explains how you can create a *.vsix file.
1. Clone the repository with ``git clone --recursive https://github.com/JuliaEditorSupport/julia-vscode.git``.
2. Execute ``npm install``.
3. Execute ``vsce package``. If ``vsce`` is not on your system, you can install it with ``npm install -g vsce``.