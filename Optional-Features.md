In addition to the regular **Emacs+** plugin, there are is an optional sub-feature that adds a number of bindings that usurp some of the standard **Eclipse** bindings.  These are separated out, as many users may prefer the bindings they would otherwise overwrite.  The optional bindings are present when the _**Emacs+ Options**_ feature is installed.  The MacOS binding features just use the Mac's **Command** key as **Meta** rather than **Options** (**Alt**).

<details>
<summary><b>Getting Information about Commands and their Bindings</b></summary>

The following commands display their results in a Console window (except where noted). 
* **Apropos Command** (Optional binding - _**Ctrl-H A**_): Reads a string from the minibuffer and displays list of matching commands.
* **Describe Bindings** (Optional binding - _**Ctrl-H B**_): Shows a list of all currently active key bindings and the associated commands.
* **Describe Key Briefly** (Optional binding - _**Ctrl-H-C**_): Reads a key sequence from the minibuffer and displays the command name in the status bar.
* **Describe Command** (Optional bindings - _**Ctrl-H D**_, _**Ctrl-H F**_): Reads a command name from the minibuffer and displays information about it.
* **Describe Key** (Optional binding - _**Ctrl-H K**_): Reads a key sequence from the minibuffer and displays information about the associated command.
* **Describe Variable** (Optional binding - _**Ctrl-H V**_): Reads an **Emacs+** variable name from the minibuffer and displays information about it.
* **Emacs+ News** (Optional binding - _**Ctrl-H N**_): Display a history of user visible changes to **Emacs+**.
* **Where Is Command** (Optional binding - _**Ctrl-H W**_): Reads a command name from the minibuffer and displays just the key-binding information about it.
* **Describe Help Commands** (Optional binding - _**Ctrl-H ?**_): Provide help about the Emacs+ help commands.

As a side effect, since in Eclipse's default binding scheme, _**Ctrl-H**_ is used to open the search dialog window, that command is rebound to:
  - **Open Search Dialog** (Optional binding _**Ctrl+H S**_): Opens the default Eclipse search dialog window. 
</details>

<details open><summary><b>Other Optional Bindings</b></summary>

### Keyboard Macro Commands ###
- **Kbd Macro Start** (_**`<F3>`**_): Start the definition of a Kbd Macro
- **Kbd Macro End Or Call** (_**`<F4>`**_): end definition or execute the most recent Kbd Macro
### Sexp Commands: ###
- **Forward Balanced Expression** (_**Alt-RIGHT**_)
  - Rebind override - **Forward History** (_**Ctrl-X-RIGHT**_)
- **Backward Balanced Expression** (_**Alt-LEFT**_)
  - Rebind override - **Backward History** (_**Ctrl-X-LEFT**_)
- **Down List** (_**Ctrl-Alt-DOWN**_)
- **Backward Up List** (_**Ctrl-Alt-UP**_)
### Paragraph, Line and Character Commands: ###
- **Forward paragraph** (_**Ctrl-DOWN**_): Move forward to end of paragraph
- **Backward paragraph** (_**Ctrl-UP**_): Move backward to start of paragraph
- **Open line** (_**Ctrl-O**_): Insert newline and leave cursor before it
  - Rebind override - **Show Outline:** (_**Ctrl-]**_).
- **New Line Indent** (_**Ctrl-J**_): Insert newline, move cursor and potentially indent
  - Any potential indentation is handled directly by the current editor
- **Transpose Characters** (_**Ctrl-T**_)
  - Rebind override - **Show Hierarchy:** (_**Ctrl-[**_)
### Miscellaneous: ###
- **Undo+** (_**Ctrl-/**_)
  - Rebind override - **Toggle Comment** (_**Alt-;**_) or (_**ESC-;**_) (aka comment-dwim in GNU-Emacs)
- **Next View** (_**Ctrl-Alt-SHIFT-L**_)
- Named Registers - Alternate bindings
  - **Copy To Register** (_**Ctrl-X X**_)
  - **Insert Register** (_**Ctrl-X G**_)
  - **Jump To Register** (_**Ctrl-X J**_)
  - **Point To Register** (_**Ctrl-X /**_)
### Numeric Arguments: ###
- **Digit Argument** (_**Ctrl--, Ctrl-0, Ctrl-1, Ctrl-2, Ctrl-3, Ctrl-4, Ctrl-5, Ctrl-6, Ctrl-7, Ctrl-8, Ctrl-9**_) controlled by an Emacs+ preference (For Mac OS X users, this applies to _**Command-<some number>**_)
  - To enable the use of _**Ctrl-\<number\>**_ as digit-argument the Force digit-argument interpretation preference should be set. A number of editors plugins use _**Ctrl-\<some number\>**_ as either a command or a prefix argument (for example, the java editor uses _**Ctrl-2**_ as a prefix key for assorted Quick Assist functionality). When the preference is on, then all the _**Ctrl-\<number\>**_ keys will always provide the digit-argument functionality. If the preference is off, then no overlapping _**Ctrl-\<number\>**_ keys will provide the digit-argument functionality. To make sure that Eclipse's internal key bindings are built consistently, a restart of the workbench is strongly suggested whenever the preference is changed.
### Shift Selection: ###
GNU-style shift select mode: Holding down the `SHIFT` key while typing a cursor motion command sets the mark before moving point so that the region extends from the original position of point to its new position. Any subsequent `SHIFT`ed cursor motion command avoids setting the mark anew; therefore, a series of shifted cursor motion commands will continuously extend the region. In addition to the usual ways of deactivating the mark, the mark is deactivated by any un`SHIFT`ed cursor motion command.
- Forward Character (_**Ctrl-SHIFT-F**_)
- Backward Character (_**Ctrl-SHIFT-B**_)
  - Rebind override - Toggle Breakpoint (_**Ctrl-X `<SPACE>`**_). See GUD bindings below
- Forward Word (_**Alt-SHIFT-F**_)
- Backward Word (_**Alt-SHIFT-B**_)
- Forward Sexp (_**Ctrl-Alt-SHIFT-F**_)
- Backward Sexp (_**Ctrl-Alt-SHIFT-B**_)
- Next Line (_**Ctrl-SHIFT-N**_)
- Previous Line (_**Ctrl-SHIFT-P**_)
- Forward Paragraph (_**Ctrl-SHIFT-DOWN**_)
- Backward Paragraph (_**Ctrl-SHIFT-UP**_)
- Begin Line (_**Ctrl-SHIFT-A**_)
- End Line (_**Ctrl-SHIFT-E**_)
- Scroll Up (_**Ctrl-SHIFT-V**_)
- Scroll Down (_**Alt-SHIFT-V**_)
- **Shift Select Mode** (_**unbound**_): Toggle value on command. If set, enable GNU-style shift-selection (see the GNU Emacs manual for more information)
 - If called with _**Ctrl-U**_, show current value without change
### GNU-style GUD bindings for debugging: ###
- Toggle Breakpoint (_**Ctrl-X <SPACE>, Ctrl-X Ctrl-A <SPACE>**_): Toggle a breakpoint on the source line that point is on.
- Step Into (_**Ctrl-C Ctrl-S, Ctrl-X Ctrl-A Ctrl-S**_): Execute a single line of code.  If the line contains a function call, execution stops after entering the called function.
- Step Over (_**Ctrl-C Ctrl-N, Ctrl-X Ctrl-A Ctrl-N**_): Execute a single line of code, stepping across entire function calls
- Resume (_**Ctrl-C Ctrl-R, Ctrl-X Ctrl-A Ctrl-R**_): Continue execution without specifying any stopping point.
- Run To-line (_**Ctrl-C Ctrl-U, Ctrl-X Ctrl-A Ctrl-U**_): Continue execution to the line point is on
- Step Return (_**Ctrl-C Ctrl-F, Ctrl-X Ctrl-A Ctrl-F**_): Run the program until the current stack frame returns or stops for some other reason.

</details>

<details><summary><b>Optional MacOS Bindings</b></summary>


</details>

<br>

  [◀️ Miscellaneous](Miscellaneous) &nbsp;&nbsp; [![Docs](https://github.com/user-attachments/assets/6e0e8f98-df1e-4005-a624-129a03728373)](EmacsPlus)  &nbsp;&nbsp; [Contents ▶️](EmacsPlus)