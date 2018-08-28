# Running test versions of `julia-vscode`
### Summary
Currently you need the following Julia packages installed to your default package directory:
- CSTParser (v0.4.1/master)
- StaticLint (v0.0.1/master)
- DocumentFormat (master)
- LanguageServer (SL4)
- Revise

For vscode you will need the `j0.7` branch of [julia-vscode](https://github.com/ZacLN/julia-vscode/tree/j0.7) from my fork. You'll need to uninstall any existing version vscode and clone to `~/.vscode/extensions`. Building this requires TypeScript and npm (`tsc -p` and `npm install`).

It's not stable but should be usable.

I'll follow this up with an overview of how the packages interact and where best people could contribute if they wish.

(28/8/2018)