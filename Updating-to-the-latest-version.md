# Option 1

This explains how you can always use the latest ``master`` version of the extension.
1. Make sure you have uninstalled the Julia VS Code extension.
2. Clone the repository with `git clone https://github.com/julia-vscode/julia-vscode` in the folder `~/.vscode/extensions`.
3. Change into the `julia-vscode` folder.
4. Run `git submodule update --init --recursive`
5. Execute `npm run update2latest`.
6. Execute `npm run webpack`.

Whenever you want to get the latest version of the extension, simply execute the command `npm run update2latest` again. That will pull the latest version from git (and handle the submodules properly) and compile the extension.

# Option 2

This explains how you can create a *.vsix file.
1. Clone the repository with `git clone https://github.com/julia-vscode/julia-vscode`.
2. Change into the `julia-vscode` folder.
3. Run `git submodule update --init --recursive`
4. Execute `npm install`.
5. Execute `npm run package`. If `vsce` is not on your system, you can install it with `npm install -g vsce`.

If you want to install the vsix file from the command line for testing run:
1. Execute `code --install-extension .\language-julia-*.vsix` where * is the version created above.

Note: If `vsce` fails with an an error similar to `Error: Command failed: npm list --production --parseable --depth=99999` ensure you are running the latest npm with `npm install npm@latest -g` and `npm update`