## Buffer Editing Commands

**Emacs+** is a child key scheme of the Eclipse provided **Emacs** scheme (which implements a number of the most basic movement and editing commands and their bindings).  In general, only commands that are new to or extended in **Emacs+** are documented here.  

Also, in most cases if the command binding starts with _**Alt**_, _**ESC**_ may be used instead. 

<details><summary><b>Line and Character Commands</b></summary>

- **Forward block of lines** - (_**unbound**_): Move down _n_ lines (default 6)
- **Backward block of lines** - (_**unbound**_): Move up _n_ lines (default 6)
  - The value of _n_ may be set on the preference page
- **Delete Trailing Whitespace** - (_**unbound**_): Delete all the trailing whitespace in the current buffer
  - Differs from the Eclipse command in that it respects narrowing created by _**Ctrl-X N N**_ and friends
- **Goto Char** - (_**unbound**_): Move point to specified character position
- **Goto Line** - (_**Alt-G**_): Goto line, counting from line 1 at beginning of buffer.
  - Move point in the current buffer, and leave mark at the previous position.
- **Recenter Top Bottom** - (_**Ctrl-L**_): Enhance Eclipse recenter to move current line to window center, top, and bottom, successively.
  - With no prefix argument, the first call redraws the frame and centers point vertically within the window.  Successive calls scroll the window, placing point on the top, bottom,  and middle consecutively.
  - If called with _**Ctrl-U**_, move current line to window-line universal argument.
- **Reposition Window** - (_**Ctrl-Alt-L**_): Make the current definition visible (if possible, depending on the editor type).
  - If called with _**Ctrl-U**_, move point to the beginning of the definition.
- **Count Lines Buffer** - (_**Ctrl-X L**_):  Print number of lines in current buffer, and how many are before or after point
- **Count Lines Region** - (_**Alt-=**_):  Print number of lines and characters in the region
- **Count Matches** - (_**unbound**_):  Print and return number of matches for REGEXP following point
- **What Cursor Position** - (_**Ctrl-X =**_):  Print information on cursor position
- **What Line** - (_**unbound**_):  Print the current buffer line number and narrowed line number of point
- **Zap to Char:** - (_**Alt-Z**_) - Combines killing with searching: It reads a character and kills from point up to (and including) the next occurrence of that character in the buffer.
  - A numeric argument acts as a repeat count
  - A negative argument means to search backward and kill text before point.
- **Line Number Mode** - (_**unbound**_): Toggle display of line numbers in the buffer
- **Hl Line Mode** - (_**unbound**_): Toggle mode that highlights the line about the buffer's point in all buffers globally
- **Global Whitespace Mode** - (_**unbound**_): Toggle display of whitespace in the buffer

</details>
<details><summary><b>Text Selection</b></summary>

**Emacs+** treats text selection as if _transient-mark-mode_ is always enabled. It modifies the motion keys (including: _**C-f, C-b, M-f, M-b, C-n, C-p, C-a, C-e, M-<, M->,**_ etc.) to extend the current selection when adjacent to an active selection or activated mark.
- **Mark Paragraph** (_**Alt-H**_): Select forward one paragraph
- **Mark Word** (_**Alt-@**_): Select forward one word
- **Mark Sexp** (_**Ctrl-Alt-SPACE**_): Select forward one sexp (balanced expression)
- **Mark Whole Buffer** (_**Ctrl-X H**_): select entire buffer, putting point at the beginning and mark at the end
  - Corrects Eclipse semantics of Select All
- **Keyboard Quit** (_**Ctrl-G**_):  deactivate the current selection (does not change point or mark)
  - Corrects Eclipse semantics

</details>
