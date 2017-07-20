To upgrade to the latest version inorder to enable new features/bug fixes before the next release:
1. Make sure you have `git` installed.
2. Find your `julia-vscode` install directory. On linux this is found in `~/.vscode/extensions` and should be similarly located on Mac/Windows. Enter the directory.
3. Update the `julia-vscode` plugin by running `git pull`
4. Update the `LanguageServer` Julia package by `cd scripts/languageserver/packages/LanguageServer` then `git pull`.
5. Update the `CSTParser` Julia package by `cd ../CSTParser` then `git pull`.
6. Restart `vscode`.

Note that the `master` versions of `julia-vscode` may be less/more stable than the latest release.