To turn on debug mode:
- Open the `julia-vscode` install directory, on Linux this is located in `~/.vscode/extensions/`.
- Open `scripts/languageserver/main.jl`.
- Edit the line starting `server = LanguageServer(...` (around line 26) to change `ls_debug_mode` to true.
- Restart `vscode`.