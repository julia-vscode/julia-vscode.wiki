# Running code

There are various keybindings that run code:
* ``Ctrl+Enter``: if no code is selected, run the current line in the REPL and advance the cursor to the next line. If code is selected, run the selection in the REPL.
* ``Alt+Enter``: run the code block that encloses the current cursor position in the REPL and advance the cursor to the next code block.
* ``Shift+Enter``: run the code cell that encloses the current cursor position in the REPL, and advance the cursor to the beginning of the next cell. Cells are delimited by the special `#%%` comment on a line by itself.


## Replicating Juno shortcuts

If you are used to the keyboard shortcuts in Juno, and wish to replicate them in VS-Code, add the entries [from here](https://gist.github.com/kescobo/3bc5416d83343ebe53da73813d4a61e6) to your custom keyboard shortcuts file (credit: Sebastian Pfitzner).