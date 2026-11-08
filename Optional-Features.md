
In addition to the regular **Emacs+** plugin, there are is an optional sub-feature that adds a number of bindings that usurp some of the standard **Eclipse** bindings.  These are separated out, as many users may prefer the bindings they would otherwise overwrite.  The optional bindings are present when the _**Emacs+ Options**_ feature is installed.  The MacOS binding features just use the Mac's **Command** key as **Meta** rather than **Options** (**Alt**).

The notation _Rebind override_ shows the command that has had its binding replaced by the preceding command, followed by its new binding. 

<details>
<summary><b>Getting Information about Commands and their Bindings</b></summary>

The following commands display their results in a Console window (except where noted).
* **Apropos Command** (_**C-h a**_): Reads a string from the minibuffer and displays list of matching commands.
* **Describe Bindings** (_**C-h b**_): Shows a list of all currently active key bindings and the associated commands.
* **Describe Key Briefly** (_**C-h-c**_): Reads a key sequence from the minibuffer and displays the command name in the status bar.
* **Describe Command** (_**C-h d**_, _**C-h f**_): Reads a command name from the minibuffer and displays information about it.
* **Describe Key** (_**C-h k**_): Reads a key sequence from the minibuffer and displays information about the associated command.
* **Describe Variable** (_**C-h v**_): Reads an **Emacs+** variable name from the minibuffer and displays information about it.
* **Emacs+ News** (_**C-h n**_): Display a history of user visible changes to **Emacs+**.
* **Where Is Command** (_**C-h w**_): Reads a command name from the minibuffer and displays just the key-binding information about it.
* **Describe Help Commands** (_**C-h ?**_): Provide help about the Emacs+ help commands.\
\
Additionally, since in Eclipse's default binding scheme, _**C-h**_ is used to open the search dialog window, that command is rebound to:
  - _Rebind override_ - **Open Search Dialog** (_**C-h s**_): Opens the default Eclipse search dialog window.

</details>

<details><summary><b>GNU-style GUD (Grand Unified Debugger) bindings</b></summary>

Bindings for _Eclipse_ version of the GUD Commands:
- **Toggle Breakpoint** (_**C-x <SPACE>, C-x C-a <SPACE>**_): Toggle a breakpoint on the source line that point is on.
- **Step Into** (_**C-c C-s, C-x C-a C-s**_): Execute a single line of code.  If the line contains a function call, execution stops after entering the called function.
- **Step Over** (_**C-c C-n, C-x C-a C-n**_): Execute a single line of code, stepping across entire function calls
- **Resume** (_**C-c C-r, C-x C-a C-r**_): Continue execution without specifying any stopping point.
- **Run To-line** (_**C-c C-u, C-x C-a C-u**_): Continue execution to the line point is on
- **Step Return** (_**C-c C-f, C-x C-a C-f**_): Run the program until the current stack frame returns or stops for some other reason.
- **Inspect** (_**C-c C-p, C-x C-a C-p**_): Inspect the result of evaluating the (selected) text at point
</details>

<details><summary><b>Shift Selection</b></summary>

GNU-style shift select mode: Holding down the _**`<SHIFT>`**_ key while typing a cursor motion command sets the mark before moving point so that the region extends from the original position of point to its new position. Any subsequent shifted cursor motion command avoids setting the mark anew; therefore, a series of shifted cursor motion commands will continuously extend the region. In addition to the usual ways of deactivating the mark, the mark is deactivated by any unshifted cursor motion command.
- **Forward Character** (_**C-`<SHIFT>`-f**_)
- **Backward Character** (_**C-`<SHIFT>`-b**_)
  - Rebind override - **Toggle Breakpoint** (_**C-x `<SPACE>`**_). See GUD bindings below
- **Forward Word** (_**M-`<SHIFT>`-f**_)
- **Backward Word** (_**M-`<SHIFT>`-b**_)
- **Forward Sexp** (_**C-M-`<SHIFT>`-f**_)
- **Backward Sexp** (_**C-M-`<SHIFT>`-b**_)
- **Next Line** (_**C-`<SHIFT>`-n**_)
- **Previous Line** (_**C-`<SHIFT>`-p**_)
- **Forward Paragraph** (_**C-`<SHIFT>`-DOWN**_)
- **Backward Paragraph** (_**C-`<SHIFT>`-UP**_)
- **Begin Line** (_**C-`<SHIFT>`-a**_)
- **End Line** (_**C-`<SHIFT>`-e**_)
- **Scroll Up** (_**C-`<SHIFT>`-v**_)
- **Scroll Down** (_**M-`<SHIFT>`-v**_)
- **Shift Select Mode** (_unbound_): Toggle value on command. If set, enable GNU-style shift-selection (see the GNU Emacs manual for more information)
  - If called with _**C-u**_, show current value without change

</details>

<details><summary><b>Other Optional Bindings</b></summary>

### Keyboard Macro Commands ###
- **Kbd Macro Start** (_**`<F3>`**_): Start the definition of a Kbd Macro
- **Kbd Macro End Or Call** (_**`<F4>`**_): end definition or execute the most recent Kbd Macro
### Sexp Commands: ###
- **Forward Balanced Expression** (_**M-`<RIGHT>`**_)
  - Rebind override - **Forward History** (_**C-x-`<RIGHT>`**_)
- **Backward Balanced Expression** (_**M-`<LEFT>`**_)
  - Rebind override - **Backward History** (_**C-x-`<LEFT>`**_)
- **Down List** (_**C-M-`<DOWN>`**_)
- **Backward Up List** (_**C-M-`<UP>`**_)
### Paragraph, Line and Character Commands: ###
- **Forward paragraph** (_**C-`<DOWN>`**_): Move forward to end of paragraph
- **Backward paragraph** (_**C-`<UP>`**_): Move backward to start of paragraph
- **Open line** (_**C-o**_): Insert newline and leave cursor before it
  - Rebind override - **Show Outline:** (_**C-]**_).
- **New Line Indent** (_**C-j**_): Insert newline, move cursor and potentially indent
  - Any potential indentation is handled directly by the current editor
- **Transpose Characters** (_**C-t**_)
  - Rebind override - **Show Hierarchy:** (_**C-[**_)
### Numeric Arguments: ###
- **Digit Argument** (_**C--, C-0, C-1, C-2, C-3, C-4, C-5, C-6, C-7, C-8, C-9**_) controlled by an Emacs+ preference (For Mac OS X users, this applies to _**Command-<some number>**_)
  - To enable the use of _**C-\<number\>**_ as digit-argument the Force digit-argument interpretation preference should be set. A number of editors plugins use _**C-\<some number\>**_ as either a command or a prefix argument (for example, the java editor uses _**C-2**_ as a prefix key for assorted Quick Assist functionality). When the preference is on, then all the _**C-\<number\>**_ keys will always provide the digit-argument functionality. If the preference is off, then no overlapping _**C-\<number\>**_ keys will provide the digit-argument functionality. To make sure that Eclipse's internal key bindings are built consistently, a restart of the workbench is strongly suggested whenever the preference is changed.

### Language Specific Functionality: ###
- **Open Declaration** (_**M-.**_): Open an editor on the selected element.  The mark is set on the current location before the command is executed.
  - Currently available in Java, JavaScript, C/C++, and (Aptana) Ruby
- **Select Enclosing Element** (_**C-M-u**_): Select the enclosing element
  - Currently available in Java and JavaScript
### Miscellaneous: ###
- **Undo+** (_**C-/**_)
  - Rebind override - **Toggle Comment** (_**M-;**_) or (_**ESC-;**_) (aka comment-dwim in GNU-Emacs)
- **Next View** (_**C-M-`<SHIFT>`-l**_)
- Named Registers - Alternate bindings
  - **Copy To Register** (_**C-x x**_)
  - **Insert Register** (_**C-x g**_)
  - **Jump To Register** (_**C-x j**_)
  - **Point To Register** (_**C-x /**_)
</details>


<br>

  [◀️ Miscellaneous](Miscellaneous) &nbsp;&nbsp; [![Docs](https://github.com/user-attachments/assets/6e0e8f98-df1e-4005-a624-129a03728373)](EmacsPlus)  &nbsp;&nbsp; [Contents ▶️](EmacsPlus)