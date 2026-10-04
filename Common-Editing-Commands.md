## Buffer Editing Commands

<details><summary><b>Line and Character Commands</b></summary>

- **Forward block of lines** - (_**unbound**_): Move down _n_ lines (default 6)
- **Backward block of lines** - (_**unbound**_): Move up _n_ lines (default 6)
  - The value of _n_ may be set on the preference page
- **Delete Trailing Whitespace** - (_**unbound**_): Delete all the trailing whitespace in the current buffer
  - Differs from the Eclipse command in that it respects narrowing created by _**Ctrl-X N N**_ and friends
- **Goto Char** - (_**unbound**_): Move point to specified character position
- **Goto Line** - (_**Alt-G**_): Goto line, counting from line 1 at beginning of buffer.
  - Move point in the current buffer, and leave mark at the previous position.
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

<details><summary><b>Line Sorting</b></summary>

The _Sort_ commands can be called with an argument to affect their behavior.
- Sort Lines (_**unbound**_): Sort lines in region alphabetically
  - Ignores initial spacing on each line
  - If called with an argument, sort in descending order
- Sort Fields (_**unbound**_): Sort lines in region lexicographically by the _ARGth_ field (default 1) of each line.
  - Fields are separated by whitespace and numbered from 1 up.
  - If called with a negative argument, sorts by the _ARGth_ field counted from the right.
- Sort Numeric Fields (_**unbound**_): Sort lines in region numerically by the _ARGth_ field of each line.
  - The field may begin with "0x" or "0" for hexadecimal and octal values
- Sort Fold Case (_**unbound**_): Toggle whether alphabetic case affects the sort order.
  - If called with an argument, show current value without changing it
- Reverse Region (_**unbound**_): Reverse the order of lines in a region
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
- **Replacement Commands** - These differ from Emacs behavior by incrementally searching for the search-string as in the Search commands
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

<details><summary><b>Space Handling</b></summary>

- Back To Indent (_**Alt-M**_): Move point to first non-whitespace character on the line
- Delete Blank Lines (_**Ctrl-X Ctrl-O**_):
  - On blank line, delete all surrounding blank lines, leaving just one
  - On isolated blank line, delete that one
  - On non-blank line, delete any immediately following blank lines
- Delete Horizontal Space (_**Alt-\**_): Delete all tabs and spaces from around the cursor
- Just One Space (_**Alt-SPACE**_): Delete all spaces and tabs around the cursor, leaving one space
- Split Line (_**Ctrl-Alt-O**_): Split current line, moving portion beyond point vertically down
- Join Line, Delete Indentation (_**Alt-^**_): Join this line to previous line and fix up whitespace at join
  - If called with _**Ctrl-U**_, then join to the following line

</details>

<div align="left">

<details><summary><b>Indenting and Alignment</b></summary>

Eclipse does not provide a way to reliably determine whether a given editor class has been configured to use tabs or spaces.  Therefore, Emacs+ uses the setting of the default tabs preference setting (_Preferences> General> Editors> Text Editors> Insert spaces for tabs_) to determine the most likely appropriate behavior (_N.B._ different editors use different preferences - or even internal heuristics - when inserting tabs/spaces).

- **Align Regexp** (_**unbound**_): Align the current region using an ad-hoc rule read from the minibuffer.
  - Prompts for the regexp to align with.  If no prefix _ARG_ was specified, you only need to supply the characters to be lined up and any preceding whitespace is replaced.
  - If a prefix arg is specified, the full regexp with parenthesized whitespace should be supplied; it will also prompt for which parenthesis group within regexp to modify, the amount of spacing to use, and whether or not to repeat the rule throughout the line.
- **Indent Rigidly** (_**Ctrl-X TAB**_): Indent all lines starting in the region sideways by _ARG_ columns (default 1)
  - You can remove all indentation from a region by giving a large negative _ARG_.
- **Indent For Tab** (_**unbound**_): Indent line or region in the proper way for the current major mode
  - This command is not bound to `TAB` by default as **Emacs+** tries not to rebind fundamental keys, particularly when a key like `TAB` is overloaded within Eclipse and rebinding may interfere with this overloading (e.g. tabbing through method arguments during content assist).  However, it can be bound to `TAB` on the keys preference page using the dropdown next to the Binding: key field entry. (Ensure that the When: field is set to Editing Text, so that the binding doesn't override the behavior of `TAB` in other contexts.)
  - The command uses heuristics to invoke the most likely indent command (if one can be found) for a given editor; else inserts tabs (or the equivalent spaces as described below).  It should not be bound to _**Ctrl+I**_, as that will result in a no-op.
  - If called with _**Ctrl-U**_, then insert tabs or spaces at the beginning of the region and on each following line of the region.

</details>

<br>

 [◀️ Invocation](Command-Invocation) 
 &nbsp;&nbsp; [![Docs](https://github.com/user-attachments/assets/6e0e8f98-df1e-4005-a624-129a03728373)](EmacsPlus) &nbsp;&nbsp;  [Advanced Commands ▶️](Advanced-and-Extended-Commands)

</div>
