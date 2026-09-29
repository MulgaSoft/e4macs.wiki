<details><summary><b>Balanced Expression Behavior</b></summary>

These commands deal with _balanced expressions_ , also called _s-expressions_ or _sexps_.  Balanced expressions typically include symbols, numbers, and string constants, as well as any pair of matching delimiters and their contents.  If the _**Force strict balanced-expression interpretation**_ preference is set (default) then the commands will not move out of the containing expression
- Forward Sexp (_**Ctrl-Alt-F**_): Move forward one sexp (balanced expression)
- Backward Sexp (_**Ctrl-Alt-B**_): Move back one sexp (balanced expression)
- Kill Sexp (_**Ctrl-Alt-K**_): Kill forward one sexp (balanced expression)
- Backward Kill Sexp (_**Ctrl-Alt-BS**_): Kill backward one sexp (balanced expression)
- Mark Sexp (_**Ctrl-Alt-SPACE**_): Select forward one sexp (balanced expression)
- Down List (_**Ctrl-Alt-D**_): Move forward down one level of brackets
- Up List (_**unbound**_): Move backward out of one level of brackets
  - With a negative argument, the command moves backward and up one or more levels
- Backward Up List (_**Ctrl-Alt-U**_): Move backward out of one level of bracketed expressions
  - With a negative argument, the command moves forward and up one or more levels

</details>

<details><summary><b>Keyboard Macros</b></summary>

A keyboard macro is a command defined by the Eclipse user to stand for another sequence of command and key invocations.  Once kbd macros have been saved, they can be set up for subsequent auto-loading on Eclipse restart via the _Kbd Macros Preferences_ page.  
<details><summary><b>A Note to the Wary</b></summary>
For some additional information and caveats see keyboard macros in Emacs+.  [The current version of **Emacs+** keyboard macros does not support editing kbd macros.]

**NB**: Certain features of Eclipse's specialized editors can impact the creation of keyboard macros.  For example, the Java editor provides options for the auto-closing of parentheses, brackets, strings, etc.  Along with this it adds the convenience of letting the user type the closing syntax, and rather than re-inserting the close it moves forward to the next position.  Unfortunately, Eclipse doesn't expose this in a way Emacs+ can detect, so when defining a keyboard macro, users should avoid typing the closing syntax when it has already been inserted and use _**Ctrl-F**_ instead.
</details>

- **Kbd Macro Start** (_**Ctrl-X (**_): Start the definition of a Kbd Macro
  - If called with _**Ctrl-U**_, append keys to the last keyboard macro after re-executing it.
  - If called with _**Ctrl-U Ctrl-U**_, append keys to the last keyboard macro without re-executing it.
- **Kbd Macro End** (_**Ctrl-X**_)): End the definition of a Kbd Macro
- **Kbd Macro End Or Call** (Optional-binding _**\<F4\>**_): If a Kbd Macro is being defined, end the definition; otherwise, execute the most recent Kbd Macro
- **Kbd Macro Cal**l (_**Ctrl-X E**_, _**Ctrl-X Ctrl-K K**_): Execute the most recent Kbd Macro
  - If called with _**Ctrl-U 0**_ repeat Kbd Macro execution until error/interrupt
- **Save Kbd Macro**: Save the named Kbd Macro to an external file
- **Load Kbd Macro**: Load the named Kbd Macro from an external file
  - By default Kbd Macros are saved to the Emacs+ state area (_\<your workspace\>/.metadata/.plugins/com.mulgasoft.emacsplus/kbdmacros_).  Use the _Kbd Macro Storage Directory_ preference to specify a different location.  The preference can be found in _Preferences> General> Keys> Emacs+ Preferences> Kbd Macros_.
- **Apply Macro To Region Lines** (_**Ctrl-X Ctrl-K R**_): Run the most recent Kbd Macro on each line that begins in the region
- **Name Last Kbd Macro** (_**Ctrl-X Ctrl-K N**_): Give a command name (for the duration of the Eclipse session) to the most recently defined keyboard macro
  - Defining a keyboard macro in this way makes it a valid command name for calling with `M-x'.  To enable this, the **Emacs+ Keyboard Macros** category must be in the list of **Executable Command Categories** in the **Emacs+** Preferences.  See the command categories discussion for additional information
- **Kbd Macro Bind To Key** (_**Ctrl-X Ctrl-K B**_): Offer to bind last macro to a key when not defining or executing a macro
  - If called with _**Ctrl-U**_, prompt for named Kbd Macro to bind
  - **IMPORTANT**: Due to internal constraints, the key sequence can not end with a modifier key (i.e. use _**Ctrl-X Ctrl-K A**_ not _**Ctrl-X Ctrl-K Ctrl-A**_)
- **Kbd Macro Cycle Ring Next** (_**Ctrl-X Ctrl-K Ctrl-N**_): Rotate the keyboard macro ring to the next macro (defined earlier)
- **Kbd Macro Cycle Ring Previous**  (_**Ctrl-X Ctrl-K Ctrl-P**_): Rotate the keyboard macro ring to the previous macro (defined later)
- **View Kbd Macro** (_**Ctrl-X Ctrl-K Ctrl-E**_): View Kbd Macro
  - If called with _**Ctrl-U**_, prompt for named Kbd Macro to view

</details>

<details><summary><b>Tags-like Search</b></summary>

Adapt some of the **Emacs** bindings used by _tags-search_ to Eclipse.  These commands use a subset of the functionality available in Eclipse's **Search Dialog Window**.  They search for the minibuffer string in the Project, current Working Set, or Workspace.  The minibuffer string is pre-populated with the current selection, or next word (if on the same line) and can be edited by the user.
- Additionally:
  - When initiating the search, the current location is stored in a ring buffer.  Use _pop-tag-mark_ (_**Alt-\***_) to return this location.
  - regular expressions may be used in the search string
  - The binding (_**Alt-,**_) is analogous to _tags-loop-continue_.
  - _**Alt-C**_ - Toggles the case sensitivity of the search string
- **Search in Project** (_**Alt-S**_): Search for minibuffer text in the Project
- **Search in Working Set** (_**Ctrl-U Alt-S**_): Search for minibuffer text in the Current Working Set (or Workspace, if no Working Set)
- **Search in Workspace** (_**Ctrl-U Ctrl-U Alt-S**_): Search for minibuffer text in the Workspace
- **Occur** (_**unbound**_): Search for minibuffer text in the current buffer
- **List Matching Lines** (_**unbound**_): alias for Occur

When focus is in the search results window:
- **Next** (_**Alt-,**_): Navigate to the next search result
- **Previous** (_**Ctrl-,**_): Navigate to the previous search result

When focus is in the text editor window:
- **Pop Tag Mark** (_**Alt-\***_): Pop back to where the last search command was invoked

</details>

<br>

[◀️ Common Commands](Common-Editing-Commands) &nbsp;&nbsp; [![Docs](https://github.com/user-attachments/assets/6e0e8f98-df1e-4005-a624-129a03728373)](EmacsPlus)  &nbsp;&nbsp; [Window Navigation ▶️](Window-Navigation)
