<details open><summary><b>Narrow Region</b></summary>

- **Narrow to Region** - (_**C-x n n**_):<a id="narrow-to-region"></a>  Restrict editing of the buffer to the selected region
- **Widen** - (_**C-x n w**_):<a id="widen"></a>  Remove the narrowing restriction from the buffer
</details>

<details open><summary><b>Balanced Expression Behavior</b></summary>

These commands deal with _balanced expressions_ , also called _s-expressions_ or _sexps_.  Balanced expressions typically include symbols, numbers, and string constants, as well as any pair of matching delimiters and their contents.  If the _Force strict balanced-expression interpretation_ preference is set (default) then the commands will not move out of the containing expression.
- **Forward Sexp** - (_**C-M-f**_):<a id="forward-sexp"></a>  Move forward one sexp
- **Backward Sexp** - (_**C-M-b**_):<a id="backward-sexp"></a>  Move back one sexp
- **Kill Sexp** - (_**C-M-k**_):<a id="kill-sexp"></a>  Kill forward one sexp
- **Backward Kill Sexp** - (_**C-M-`[BACKSPACE]`**_):<a id="backward-kill-sexp"></a>  Kill backward one sexp
- **Mark Sexp** - (_**C-M-`[SPACE]`**_):<a id="mark-sexp"></a>  Select forward one sexp
- **Down List** - (_**C-M-d**_):<a id="down-list"></a>  Move forward down one level of brackets
- **Up List** - (_**unbound**_):<a id="up-list"></a>  Move backward out of one level of brackets
  - With a negative argument, the command moves backward and up one or more levels
- **Backward Up List** - (_**C-M-u**_):<a id="backward-up-list"></a>  Move backward out of one level of bracketed expressions
  - With a negative argument, the command moves forward and up one or more levels

</details>

<details open><summary><b>Keyboard Macros</b></summary>

A keyboard macro is a command defined by the _Eclipse_ user to stand for another sequence of command and key invocations.  Once kbd macros have been saved, they can be set up for subsequent auto-loading on _Eclipse_ restart via the **Emacs+** _Kbd Macros Preferences_ page.
#### A Note to the Wary:
The current version of **Emacs+** keyboard macros does not support editing kbd macros. Certain features of _Eclipse_'s specialized editors can impact the creation of keyboard macros.  For example, the Java editor provides options for the auto-closing of parentheses, brackets, strings, etc.  Along with this it adds the convenience of letting the user type the closing syntax, and rather than re-inserting the close it moves forward to the next position.  Unfortunately, _Eclipse_ doesn't expose this in a way Emacs+ can detect, so when defining a keyboard macro, users should avoid typing the closing syntax when it has already been inserted and use _**C-f**_ to end the completing command instead.
- **Kbd Macro Start**  - (_**C-x `(`**_ ):<a id="kbd-macro-start"></a>  Start the definition of a Kbd Macro
  - If called with _**C-u**_, append keys to the last keyboard macro after re-executing it.
  - If called with _**C-u C-u**_, append keys to the last keyboard macro without re-executing it.
- **Kbd Macro End** - (_**C-x `)`**_ ):<a id="kbd-macro-end"></a>  End the definition of a Kbd Macro
- **Kbd Macro End Or Call** - (Optional-binding _**`[F4]`**_):<a id="kbd-macro-end-or-call"></a>  If a Kbd Macro is being defined, end the definition; otherwise, execute the most recent Kbd Macro
- **Kbd Macro Call** - (_**C-x e**_, _**C-x C-k k**_):<a id="kbd-macro-call"></a>  Execute the most recent Kbd Macro
  - If called with _**C-u 0**_ repeat Kbd Macro execution until error/interrupt
- **Save Kbd Macro** - (_**unbound**_):<a id="save-kbd-macro"></a>  Save the named Kbd Macro to an external file
- **Load Kbd Macro** - (_**unbound**_):<a id="load-kbd-macro"></a>  Load the named Kbd Macro from an external file
  - By default Kbd Macros are saved to the Emacs+ state area (_\<your workspace\>/.metadata/.plugins/com.mulgasoft.emacsplus/kbdmacros_).  Use the _Kbd Macro Storage Directory_ preference to specify a different location.  The preference can be found in _Preferences> General> Keys> Emacs+ Preferences> Kbd Macros_.
- **Apply Macro To Region Lines** - (_**C-x C-k r**_):<a id="apply-macro-to-region-lines"></a>  Run the most recent Kbd Macro on each line that begins in the region
- **Name Last Kbd Macro** - (_**C-x C-k n**_):<a id="name-last-kbd-macro"></a>  Give a command name (for the duration of the _Eclipse_ session) to the most recently defined keyboard macro
  - Defining a keyboard macro in this way makes it a valid command name for calling with _**M-x**_.  To enable this, the **Emacs+ Keyboard Macros** category must be in the list of **Executable Command Categories** in the **Emacs+** Preferences.  See the [command categories](./Command-Invocation#category-anchor) discussion for additional information
- **Kbd Macro Bind To Key** - (_**C-x C-k b**_):<a id="kbd-macro-bind-to-key"></a>  Offer to bind last macro to a key when not defining or executing a macro
  - If called with _**C-u**_, prompt for named Kbd Macro to bind
  - **IMPORTANT**: Due to internal constraints, the key sequence can not end with a modifier key (i.e. use _**C-x C-k a**_ not _**C-x C-k C-a**_)
- **Kbd Macro Cycle Ring Next** - (_**C-x C-k C-n**_):<a id="kbd-macro-cycle-ring-next"></a>  Rotate the keyboard macro ring to the next macro (i.e. defined earlier)
- **Kbd Macro Cycle Ring Previous**  - (_**C-x C-k C-p**_):<a id="kbd-macro-cycle-ring-previous"></a>  Rotate the keyboard macro ring to the previous macro (i.e. defined later)
- **View Kbd Macro** - (_**C-x C-k C-e**_):<a id="view-kbd-macro"></a> <a id="view-kbd-macro"></a>  View Kbd Macro
  - If called with _**C-u**_, prompt for named Kbd Macro to view

</details>

<details open><summary><b>Tags-like Search</b></summary>

Adapt some of the **Emacs** bindings used by _tags-search_ to _Eclipse_.  These commands use a subset of the functionality available in _Eclipse's_ **Search Dialog Window**.  They search for the minibuffer string in the Project, current Working Set, or Workspace.  The minibuffer string is pre-populated with the current selection, or next word (if on the same line) and can be edited by the user.
- Additionally:
  - When initiating the search, the current location is stored in a ring buffer.  Use _pop-tag-mark_ (_**M-`*`**_) to return this location.
  - regular expressions may be used in the search string
  - The binding (_**M-`,`**_) is analogous to _tags-loop-continue_.
  - _**M-c**_ - Toggles the case sensitivity of the search string
- **Search in Project** - (_**M-s**_):<a id="search-in-project"></a>  Search for minibuffer text in the Project
- **Search in Working Set** - (_**C-u M-s**_):<a id="search-in-working-set"></a>  Search for minibuffer text in the Current Working Set (or Workspace, if no Working Set)
- **Search in Workspace** - (_**C-u C-u M-s**_):<a id="search-in-workspace"></a>  Search for minibuffer text in the Workspace
- **Occur** - (_**unbound**_):<a id="occur"></a>  Search for minibuffer text in the current buffer
- **List Matching Lines** - (_**unbound**_):<a id="list-matching-lines"></a>  alias for Occur

When focus is in the search results window:
- **Next** - (_**M-`,`**_):<a id="next"></a>  Navigate to the next search result
- **Previous** - (_**C-`,`**_):<a id="previous"></a>  Navigate to the previous search result

When focus is in the text editor window:
- **Pop Tag Mark** - (_**M-`*`**_):<a id="pop-tag-mark"></a>  Pop back to where the last search command was invoked

</details>

<details open><summary><b>Rectangle Commands</b></summary>

Rectangle commands operate on rectangular areas of the text, i.e. all the characters between a certain pair of columns, in a certain range of lines.  A selection is typically used to denote the rectangle, but if nothing is selected, the area between point and mark is used.  _NB:_ Starting with the Galileo release of _Eclipse_, there is a block selection mode that provides useful rectangle features as well.

- **Kill Rectangle** - (_**C-x r k**_):<a id="kill-rectangle"></a>   Kill the text of the rectangle, saving its contents as the last killed rectangle
- **Delete Rectangle** - (_**C-x r d**_):<a id="delete-rectangle"></a>  Delete the text of the rectangle region
- **Yank Rectangle** - (_**C-x r y**_):<a id="yank-rectangle"></a>   Yank the last killed rectangle with its upper left corner at point
- **Open Rectangle** - (_**C-x r o**_):<a id="open-rectangle"></a>   Insert blank space to fill the space of the rectangle. This pushes the previous contents of the rectangle rightward
- **Clear Rectangle** - (_**C-x r c**_):<a id="clear-rectangle"></a>   Clear the region-rectangle by replacing all of its contents with spaces
- **Delete Whitespace Rectangle** - (_**unbound**_):<a id="delete-whitespace-rectangle"></a>   Delete initial whitespace in each of the lines on the specified rectangle
- **Replace Rectangle** - (_**C-x r t**_):<a id="replace-rectangle"></a>   Prompts for a  _**\<STRING\>**_ and replaces rectangle contents with _**\<STRING\>**_ on each line
- **String Rectangle** - (_**unbound**_):<a id="string-rectangle"></a>   Prompts for a  _**\<STRING\>**_ and replaces rectangle contents with _**\<STRING\>**_ on each line
- **String Insert Rectangle** - (_**unbound**_):<a id="string-insert-rectangle"></a>   Prompts for a  _**\<STRING\>**_ and inserts it on each line of the rectangle
</details>

<details open><summary><b>Named Registers</b></summary>

Named registers are places in which you can save text or locations for later use. They emulate and extend the venerable _TECO_'s register feature. Each register has a name which is a single character.  Once you save text in a register, you can copy it into the buffer once or many times; a location saved in a register is used by moving point to that position.  Whatever you store in a register remains there until you store something else in that register.  Additional bindings for the most common commands are available in Optional bindings.  These commands prompt for a register name (_**R**_) in the minibuffer.

- **Copy To Register** - (_**C-x r s**_):<a id="copy-to-register"></a>   Copy selection into register _**R**_
  - If called with _**C-u**_, then also delete selection
- **Copy Rectangle to Register** - (_**C-x r r**_):<a id="copy-rectangle-to-register"></a>  Copy the rectangle into register _**R**_
  - If called with _**C-u**_, then also delete the rectangle
- **Append to Register** - (_**unbound**_):<a id="append-to-register"></a>   append selection to text stored in register _**R**_
  - If called with _**C-u**_, then also delete selection
- **Prepend to Register** - (_**unbound**_):<a id="prepend-to-register"></a>   prepend selection to text stored in register _**R**_
  - If called with _**C-u**_, then also delete selection
- **Insert Register** - (_**C-x r i, C-x r g**_):<a id="insert-register"></a>   Insert contents of register _**R**_
  - If called with _**C-u**_, then position point at end of inserted text
  - If the register contains a rectangle, then it is inserted
- **Point to Register** - (_**C-x r `[SPACE]`**_):<a id="point-to-register"></a>   Store current location of point in register _**R**_
- **Jump to Register** - (_**C-x r j**_):<a id="jump-to-register"></a>   Move point to location stored in register _**R**_
- **Number To Register** - (_**C-x r n**_):<a id="number-to-register"></a>  Store a number in register _**R**_
  - If called with _**C-u**_, use universal argument as number
  - else use selection or number after point in the buffer - defaults to 0
- **Increment Register** - (_**C-x r +**_):<a id="increment-register"></a>  Augment number in register _**R**_
  - If called with _**C-u**_, use universal argument as increment, else increment by 1
- **View Register** - (_**C-x r v**_):<a id="view-register"></a>   Display what is contained in register _**R**_
- **List Registers** - (_**C-u C-x r v**_):<a id="list-registers"></a>  Display information about all named registers in use

</details>


<br>

[◀️ Common Commands](Common-Editing-Commands) &nbsp;&nbsp; [![Docs](https://github.com/user-attachments/assets/6e0e8f98-df1e-4005-a624-129a03728373)](EmacsPlus)  &nbsp;&nbsp; [Window Navigation ▶️](Window-Navigation)
