
In addition to the regular **Emacs+** plugin, there is an optional sub-feature that adds a number of bindings that usurp some of the standard _Eclipse_ bindings.  These are separated out, as many users may prefer the bindings they would otherwise overwrite.  The optional bindings are present when the _**Emacs+ Options**_ feature is installed.  The MacOS binding features just use the Mac's **Command** key as **Meta** rather than **Options** (**Alt**).

The notation _Rebind override_ shows the command that has had its binding replaced by the preceding command, followed by its new binding. 

<details open><summary><b>Getting Information about Commands and their Bindings</b></summary>

The following commands display their results in a Console window (except where noted).
- **Apropos Command** (_**C-h a**_):<a id="apropos-command"></a>  Reads a string from the minibuffer and displays list of matching commands.
- **Describe Bindings** (_**C-h b**_):<a id="describe-bindings"></a>  Shows a list of all currently active key bindings and the associated commands.
- **Describe Key Briefly** (_**C-h-c**_):<a id="describe-key-briefly"></a>  Reads a key sequence from the minibuffer and displays the command name in the status bar.
- **Describe Command** (_**C-h d**_, _**C-h f**_):<a id="describe-command"></a>  Reads a command name from the minibuffer and displays information about it.
- **Describe Key** (_**C-h k**_):<a id="describe-key"></a>  Reads a key sequence from the minibuffer and displays information about the associated command.
- **Describe Variable** (_**C-h v**_):<a id="describe-variable"></a>  Reads an **Emacs+** variable name from the minibuffer and displays information about it.
- **Emacs+ News** (_**C-h n**_):<a id="emacs+-news"></a>  Display a history of user visible changes to **Emacs+**.
- **Where Is Command** (_**C-h w**_):<a id="where-is-command"></a>  Reads a command name from the minibuffer and displays just the key-binding information about it.
- **Describe Help Commands** (_**C-h ?**_):<a id="describe-help-commands"></a>  Provide help about the Emacs+ help commands.\
\
Additionally, since in Eclipse's default binding scheme, _**C-h**_ is used to open the search dialog window, that command is rebound to:
  - _Rebind override_ - **Open Search Dialog** (_**C-h s**_): <a id="open-search-dialog"></a> Opens the default Eclipse search dialog window.

</details>

<details open><summary><b>GNU-style GUD (Grand Unified Debugger) bindings</b></summary>

Bindings for _Eclipse_ version of the GUD Commands:
- **Toggle Breakpoint** (_**C-x `[SPACE]`, C-x C-a `[SPACE]`**_):<a id="toggle-breakpoint"></a>  Toggle a breakpoint on the source line that point is on.
- **Step Into** (_**C-c C-s, C-x C-a C-s**_):<a id="step-into"></a>  Execute a single line of code.  If the line contains a function call, execution stops after entering the called function.
- **Step Over** (_**C-c C-n, C-x C-a C-n**_):<a id="step-over"></a>  Execute a single line of code, stepping across entire function calls
- **Resume** (_**C-c C-r, C-x C-a C-r**_):<a id="resume"></a>  Continue execution without specifying any stopping point.
- **Run To-line** (_**C-c C-u, C-x C-a C-u**_):<a id="run-to-line"></a>  Continue execution to the line point is on
- **Step Return** (_**C-c C-f, C-x C-a C-f**_):<a id="step-return"></a>  Run the program until the current stack frame returns or stops for some other reason.
<!-- - **Inspect** (_**C-c C-p, C-x C-a C-p**_):<a id="inspect"></a>  Inspect the result of evaluating the (selected) text at point -->
</details>

<details open><summary><b>Shift Selection</b></summary>

GNU-style shift select mode: Holding down the **`[SHIFT]`** key while typing a cursor motion command sets the mark before moving point so that the region extends from the original position of point to its new position. Any subsequent shifted cursor motion \
command avoids setting the mark anew; therefore, a series of shifted cursor motion commands will continuously extend the region. In addition to the usual ways of deactivating the mark, the mark is deactivated by any unshifted cursor motion command.
- **Forward Character** (_**C-`[SHIFT]`-f**_):<a id="forward-character"></a>
- **Backward Character** (_**C-`[SHIFT]`-b**_):<a id="backward-character"></a>
  - Rebind override - **Toggle Breakpoint** (_**C-x `[SPACE]`**_)<a id="toggle-breakpoint2"></a> . See GUD bindings above
- **Forward Word** (_**M-`[SHIFT]`-f**_):<a id="forward-word"></a>
- **Backward Word** (_**M-`[SHIFT]`-b**_):<a id="backward-word"></a>
- **Forward Sexp** (_**C-M-`[SHIFT]`-f**_):<a id="forward-sexp2"></a>
- **Backward Sexp** (_**C-M-`[SHIFT]`-b**_):<a id="backward-sexp2"></a>
- **Next Line** (_**C-`[SHIFT]`-n**_):<a id="next-line"></a>
- **Previous Line** (_**C-`[SHIFT]`-p**_):<a id="previous-line"></a>
- **Forward Paragraph** (_**C-`[SHIFT]`-`[DOWN]`**_):<a id="forward-paragraph2"></a>
- **Backward Paragraph** (_**C-`[SHIFT]`-`[UP]`**_):<a id="backward-paragraph2"></a>
- **Begin Line** (_**C-`[SHIFT]`-a**_):<a id="begin-line"></a>
- **End Line** (_**C-`[SHIFT]`-e**_):<a id="end-line"></a>
- **Scroll Up** (_**C-`[SHIFT]`-v**_):<a id="scroll-up"></a>
- **Scroll Down** (_**M-`[SHIFT]`-v**_):<a id="scroll-down"></a>
- **Shift Select Mode** (_unbound_):<a id="shift-select-mode"></a>   Toggle value on command. If set, enable GNU-style shift-selection (see the GNU Emacs manual for more information)
  - If called with _**C-u**_, show current value without change

</details>

<details open><summary><b>Other Optional Bindings</b></summary>

### Keyboard Macro Commands ###
- **Kbd Macro Start** (_**`[F3]`**_):<a id="kbd-macro-start2"></a>  Start the definition of a Kbd Macro
- **Kbd Macro End Or Call** (_**`[F4]`**_):<a id="kbd-macro-end-or-call2"></a>  end definition or execute the most recent Kbd Macro
### Sexp Commands: ###
- **Forward Balanced Expression** (_**M-`[RIGHT]`**_):<a id="forward-balanced-expression"></a>
  - Rebind override - **Forward History**: (_**C-x-`[RIGHT]`**_)<a id="forward-history"></a>
- **Backward Balanced Expression** (_**M-`[LEFT]`**_):<a id="backward-balanced-expression"></a>
  - Rebind override - **Backward History**: (_**C-x-`[LEFT]`**_)<a id="backward-history"></a>
- **Down List** (_**C-M-`[DOWN]`**_):<a id="down-list2"></a>
- **Backward Up List** (_**C-M-`[UP]`**_):<a id="backward-up-list2"></a>
### Paragraph, Line and Character Commands: ###
- **Forward paragraph** (_**C-`[DOWN]`**_):<a id="forward-paragraph3"></a>  Move forward to end of paragraph
- **Backward paragraph** (_**C-`[UP]`**_):<a id="backward-paragraph3"></a>  Move backward to start of paragraph
- **Open line** (_**C-o**_):<a id="open-line"></a>  Insert newline and leave cursor before it
  - Rebind override - **Show Outline:** (_**C-`]`**_) <a id="show-outline:"></a>
- **New Line Indent** (_**C-j**_):<a id="new-line-indent"></a>  Insert newline, move cursor and potentially indent
  - Any potential indentation is handled directly by the current editor
  - This is actually just a side-effect of removing the default _Eclipse_ binding, so that it behaves the same as `[RET]`
- **Transpose Characters** (_**C-t**_):<a id="transpose-characters2"></a>
  - Rebind override - **Show Hierarchy:** (_**C-`[`**_)<a id="show-hierarchy:"></a>
### Numeric Arguments: ###
- Digit **Universal Argument** <a id="digit-argument2"></a>(_**C-0, C-1, C-2, C-3, C-4, C-5, C-6, C-7, C-8, C-9**_): controlled by an **Emacs+** preference (For Mac OS X users, this applies to _**Command-<some number>**_)
  - To enable the use of _**C-\<number\>**_ as digit-argument the **Emacs+** _Force digit-argument interpretation_ preference should be set. This is not enabled by default as a number of editor plugins use _**C-\<number\>**_ as either a command or a prefix argument (for example, the java editor uses _**C-2**_ as a prefix key for assorted _Quick Assist_ functionality). 
    - When the preference is on, then all the _**C-\<number\>**_ keys will always provide the digit-argument functionality. 
    - If the preference is off, then no overlapping _**C-\<number\>**_ keys will provide the digit-argument functionality. 
    - To make sure that _Eclipse's_ internal key bindings are built consistently, a restart of the workbench is strongly suggested whenever the preference is changed.

### Language Specific Functionality: ###
- **Open Declaration** (_**M-.**_):<a id="open-declaration"></a>  Open an editor on the selected element.  The mark is set on the current location before the command is executed.
  - Currently available in Java, JavaScript, C/C++, and (Aptana) Ruby
- **Select Enclosing Element** (_**C-M-u**_):<a id="select-enclosing-element"></a>  Select the enclosing element
  - Currently available in Java and JavaScript
### Miscellaneous: ###
- **Undo+** (_**C-`/`**_):<a id="undo+2"></a>
  - Rebind override - **Toggle Comment** (_**M-;**_) or (_**ESC-;**_):<a id="toggle-comment"></a>  (aka comment-dwim in GNU-Emacs)
- **Next View** (_**C-M-`[SHIFT]`-l**_):<a id="next-view"></a>
- Named Registers - Alternate bindings
  - **Copy To Register** (_**C-x x**_):<a id="copy-to-register2"></a>
  - **Insert Register** (_**C-x g**_):<a id="insert-register2"></a>
  - **Jump To Register** (_**C-x j**_):<a id="jump-to-register2"></a>
  - **Point To Register** (_**C-x `/`**_):<a id="point-to-register2"></a>

</details>


<br>

  [◀️ Miscellaneous](Miscellaneous) &nbsp;&nbsp; [![Docs](https://github.com/user-attachments/assets/6e0e8f98-df1e-4005-a624-129a03728373)](EmacsPlus)  &nbsp;&nbsp; [Index ▶️](Index)