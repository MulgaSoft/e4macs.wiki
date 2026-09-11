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
<details><summary><b>Undo/Redo</b></summary>

Enhance the Eclipse **Undo** operation to (partially) mimic the Emacs linkage of undo/redo.  When performing one or more undo commands any non-edit command, other than an undo command, breaks the sequence of undo commands.  Starting from that moment, the entire sequence of undo commands just performed acts as if placed onto the undo stack (i.e. they will be redone in sequence on subsequent undo commands).  Thus, you can redo changes you have undone by typing _**Ctrl-F**_ or any other command that has no important effect, and then using the undo command(s).  Note, however, that unlike Emacs, as soon as the document is altered other than by an undo/redo command, the redo stack is discarded (as shocking as this discard may sound, this is the normal Eclipse behavior).
 - **Undo+** (_**Ctrl-/**_, _**Ctrl-\_**_, _**Ctrl-X U**_): Undo some previous change(s)
   - Enabled when the _Emacs-style undo_ preference is set (_default_) otherwise acts just as the unmodified Eclipse undo command


</details>
<details><summary><b>Kill Ring</b></summary>

The _kill ring_ expands the ability to retrieve killed text in the Eclipse text editors beyond the most recent kill/copy. The _kill ring_ remembers recent line, region and word deletions (adjacent word deletions - forward or back - are collected into a single entry) as well as balanced expression (S-expression) deletions.  By default, word deletions are not copied to the system clipboard; but balanced expression deletions are.  The length of the _kill ring_ defaults to 30 entries.  These and other _kill ring_ behaviors can be modified on the preferences page.

- **Yank** (_**Ctrl-Y**_):  Insert the last stretch of killed text
  - If called with Ctrl-U then restore the text from the kill ring, counting back from the most recent as 1
- **Yank-Pop** (_**Alt-Y**_): Replace a just-yanked stretch of killed text with a different stretch
- **Append Next Kill** (_**Ctrl-Alt-W**_): If the following command is a kill command, append its text to the last killed text instead of starting a new entry on the kill ring
- **Rotate Yank Pointer** (_**Ctrl-Alt-Y**_): Rotate the yank pointer in the kill ring - displays a hint in the status bar
- **Browse Kill Ring** (_**unbound**_): Browse the kill ring in the **Emacs+** console window.  The background is highlighted on alternate entries.
  - When the auto browse preference is checked, browse the kill ring on a Yank Pop when not preceded by a Yank
  - Supports the sub-commands:
      - **i** - insert
      - **y** - insert
      - `<SPACE>` - insert
      - `<RET>` - insert and quit** (activate text editor)
      - **n** - next entry
      - **p** - previous entry
      - **g** - refresh kill ring display
      - **q** - quit (activate text editor)
      - **U** - undo last operation in the text editor
</details>

<details><summary><b>Mark Rings</b></summary>

When the _mark_ is set in a text buffer, the previous _mark_ (if any) is pushed onto the buffer-local _mark ring_.  Each buffer remembers up to sixteen previous locations of the _mark_.  Each time a buffer is visited (or re-visited), the first _mark_ that is set is added to the global _mark ring_ (which also has a length of sixteen) as long as the entry at the top of the global _mark ring_ is not from the same buffer. Several commands allow you to set _marks_ and move between _marks_ both locally and globally.

- **Set Mark Command** (_**Ctrl-SPACE**_): Sets the _mark_ and activates it, pushing previous _mark_ to the _mark rings_
- **Push Mark** (_**Ctrl-SPACE Ctrl-SPACE**_): Sets the _mark_ without activating it, pushing previous _mark_ to the _mark rings_
- **Pop To Mark** (_**Ctrl-U Ctrl-SPACE**_): Pop the next _mark_ from the **mark ring** and move to it, saving previous _mark_ to the _mark rings_
- **Pop Global Mark** (_**Ctrl-X Ctrl-SPACE**_) : Pop the next global _mark_ from the _mark ring_ and move to it
- **Rotate Global Mark** (_**unbound**_) : Like **Pop Global Mark**, but in the reverse direction
- **Exchange Point and Mark** (_**Ctrl-X Ctrl-X**_): Swap _point_ and _mark_ and activate the selection (if necessary)
  - When called on a mouse (or other non-mark) selection, move _point_ and set _mark_, leaving it active

</details>
<details><summary><b>Text Selection</b></summary>

**Emacs+** treats text selection as if _transient-mark-mode_ is always enabled. It modifies the motion keys (including: _**C-f, C-b, M-f, M-b, C-n, C-p, C-a, C-e, M-<, M->,**_ etc.) to extend the current selection when adjacent to an active selection or activated _mark_.
- **Set Mark Command** (_**Ctrl-SPACE**_): Sets the _mark_ and activates it, pushing previous _mark_ to the _mark rings_
- **Mark Paragraph** (_**Alt-H**_): Select forward one paragraph
- **Mark Word** (_**Alt-@**_): Select forward one word
- **Mark Sexp** (_**Ctrl-Alt-SPACE**_): Select forward one sexp (balanced expression)
- **Mark Whole Buffer** (_**Ctrl-X H**_): select entire buffer, putting _point_ at the beginning and _mark_ at the end
  - Corrects Eclipse semantics of Select All
- **Keyboard Quit** (_**Ctrl-G**_):  deactivate the current selection (does not change _point_ or _mark_)
  - Corrects Eclipse semantics

</details>


<details><summary><b>Search and Replace</b></summary>

Enhances the incremental search commands and adds additional search and replace commands. Each search command has a history list (implemented as a ring buffer) traversed by **Alt-DOWN_ARROW** and **Alt-UP_ARROW**.
- **I-Search forward** (_**Ctrl-S**_) - Incremental search forward
- **Regexp I-Search forward** (_**Ctrl-Alt-S**_) - Incremental search forward for a regular expression.
- **I-Search backward** (_**Ctrl-R**_) - Incremental search backward
- **Regexp I-Search backward** (_**Ctrl-Alt-R**_) - Incremental search backward for a regular expression.  
  - **Alt-C** - Toggle the case sensitivity of the i-search
  - Wrapped searches are denoted by an asterisk in the command prompt.
  - The following sub-commands subcommands are supported on the search or query string:
    - **Ctrl-W** - Yanks the next word from the buffer onto end of the search string and search for result
    - **Ctrl-Y** - Yanks the rest of line onto the end of the search string and search for result
    - **Alt-Y** - Yanks the last killed text onto end of the search string and search for result
    - **Ctrl-Alt-W** - Delete one character from the end of the search string and search for result
    - **Ctrl-Alt-Y** - Yank one character from current position and search for result
    - **Ctrl-Q** - Quotes a control character to search for it.
    - **Ctrl-J** - Adds an end of line for matching
    - **Ctrl-G** - While searching or when search has failed cancels the input back to what has been found successfully.
    - **Ctrl-G** - When search is successful aborts and moves back to the starting point.
- **Replacement Commands** - These differ from Emacs behavior by incrementally searching for the search-string as in I-Search
  - If GNU-style yank preference is set (default) then **Ctrl-Y** and **Alt-Y** will yank and yank-pop respectively onto search string
- **replace-string** (_**unbound**_) - Replace occurrences of search-string after point with replacement string.
- **replace-regexp** (_**unbound**_) - Replace occurrences of (regular expression) search-string after starting point with (substitution expression) replacement string.
- **Query-Replace** (_**Alt-%**_) - Replace some occurrences of query-string after starting point with replacement-string.
- **Query-Replace-Regexp** (_**Ctrl-Alt-%**_) - Replace some occurrences of (regular expression) query-string after starting point with (substitution expression) replacement string.
  - As each match is found, the user must type a character saying what to do with it.  Supported characters are:
    - `<SPACE>` or y to replace one match
    - `<DEL>` or n to skip to next
    - `<RET>` or q to exit
    - **.** (period) to replace one match and exit
    - **,** (comma) to replace one match but not move point immediately
    - **!** (bang) to replace all remaining matches with no more questions

Replace commands preserve case in each match if search-string has no uppercase letters. (Preserving case means that if the string matched is all caps, or capitalized, then its replacement is uppercased or capitalized.)

</details>

<details><summary><b>Transpositions</b></summary>

All the transposition commands support negative _**Ctrl-U**_ to transpose in the opposite direction. And all (except for _**Ctrl-T**_) support _**Ctrl+U 0**_ to transpose their elements between point and mark.
- Transpose Characters (_**Ctrl-T**_):  Interchange characters around point
  - When point is at the end of a line, and _**Ctrl-T**_ is invoked without argument, it exchanges the previous two characters.
  - _NB_: the key binding for Transpose Characters, (_**Ctrl-T**_) overrides the Eclipse command _open hierarchy_ (which is rebound to _**Ctrl-[**_).
- Transpose Words (_**Alt-T**_): Interchange words around point, leaving point at end of them.
- Transpose Lines (_**Ctrl-X**_, _**Ctrl-T**_): Exchange current line and previous line, leaving point after both.
- Transpose Balanced Expressions (_**Ctrl-Alt-T**_): Interchange balanced expressions around point, leaving point at end of them.
- Transpose Paragraphs: (_**unbound**_) Interchange paragraphs around point, leaving point at the end of them.

</details>

<details><summary><b>Case Conversion</b></summary>

All the case conversion commands support _**Alt--**_ (i.e. _**Alt-`<minus>`**_) to case convert the immediately preceding word without moving the cursor.
- Capitalize (_**Alt-C**_): Capitalize the selected region or the following word
- Lowercase (_**Alt-L**_): Lower case the selected region or the following word
- Uppercase (_**Alt-U**_): Upper case the selected region or the following word

</details>

<details><summary><b>Paragraph Commands</b></summary>

- Forward paragraph (_**Alt-}**_): Move forward to end of paragraph
- Backward paragraph (_**Alt-{**_): Move backward to start of paragraph
- Mark Paragraph (_**Alt-H**_): Select forward one paragraph
- Transpose Paragraphs (_**unbound**_): Interchange the current paragraph with the next one
  - If called with positive _**Ctrl-U**_, moves the current paragraph forwards
  - If called with negative _**Ctrl-U**_, moves it backwards.
  - If called with _**Ctrl-U 0**_, exchanges the current paragraph with the one containing the mark.

</details>