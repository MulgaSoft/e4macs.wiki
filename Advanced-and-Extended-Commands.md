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


  [◀️ Editing Commands](Common-Editing-Commands) &nbsp;&nbsp; <img width="120" height="36" alt="smallest-greymulgasoft" src="https://github.com/user-attachments/assets/6e0e8f98-df1e-4005-a624-129a03728373" /> &nbsp;&nbsp;
  [Window Navigation ▶️](Window-Navigation)
