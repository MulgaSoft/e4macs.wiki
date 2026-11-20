<details open><summary><b>Line and Character Commands</b></summary>

- **Forward block of lines** - (_**unbound**_):<a id="forward-block-of-lines"></a>  Move down _n_ lines (default 6) [_from XEmacs_]
- **Backward block of lines** - (_**unbound**_):<a id="backward-block-of-lines"></a>  Move up _n_ lines (default 6) [_from XEmacs_]
  - The value of _n_ may be set on the **Emacs+** preference page
- **Delete Trailing Whitespace** - (_**unbound**_):<a id="delete-trailing-whitespace"></a>  Delete all the trailing whitespace in the current buffer
  - Differs from the _Eclipse_ command in that it respects narrowing created by _**C-x n n**_ and friends
- **Goto Char** - (_**unbound**_):<a id="goto-char"></a>  Move point to specified character position
- **Goto Line** - (_**M-g**_):<a id="goto-line"></a>  Goto line, counting from line 1 at beginning of buffer
  - Move point in the current buffer, and leave mark at the previous position
- **Zap to Char** - (_**M-z**_):<a id="zap-to-char:"></a> - Combines killing with searching: read a character and kill from point up to (and including) the next occurrence of that character in the buffer.
  - A numeric argument acts as a repeat count
  - A negative argument means to search backward and kill text before point
- **Line Number Mode** - (_**unbound**_):<a id="line-number-mode"></a>   Toggle display of line numbers in the buffer
- **Hl Line Mode** - (_**unbound**_):<a id="hl-line-mode"></a>  Toggle mode that highlights the line about the buffer's point in all buffers globally
  - _NB:_ Typically the _Eclipse_ preference _Current line highlight_ will need to be changed for this to be visible [in _General\> Editors\> Text Editors_]
- **Global Whitespace Mode** - (_**unbound**_):<a id="global-whitespace-mode"></a>  Toggle display of whitespace in the buffer

</details>

<details open><summary><b>Position Information</b></summary>

The following commands display their results in the status area at the bottom of the _Eclipse_ window.
- **Count Lines Buffer** - (_**C-x l**_):<a id="count-lines-buffer"></a>   Show the number of lines in current buffer, and how many are before or after point
- **Count Lines Region** - (_**M-=**_):<a id="count-lines-region"></a>   Show the number of lines and characters in the region
- **Count Matches** - (_**unbound**_):<a id="count-matches"></a>   Show the number of matches following point for the entered REGEXP
- **What Cursor Position** - (_**C-x =**_):<a id="what-cursor-position"></a>   Show information on cursor position
- **What Line** - (_**unbound**_):<a id="what-line"></a>   Show the current buffer line number and if narrowed, the current line number of the narrowed region
</details>

<details open><summary><b>Line Sorting</b></summary>

The _Sort_ commands can be called with an argument to affect their behavior.
- **Sort Lines** - (_**unbound**_):<a id="sort-lines"></a>  Sort lines in region alphabetically
  - Ignores initial spacing on each line
  - If called with an argument, sort in descending order
- **Sort Fields** - (_**unbound**_):<a id="sort-fields"></a>  Sort lines in region lexicographically by the _ARGth_ field (default 1) of each line.
  - Fields are separated by whitespace and numbered from 1 up.
  - If called with a negative argument, sorts by the _ARGth_ field counted from the right.
- **Sort Numeric Fields** - (_**unbound**_):<a id="sort-numeric-fields"></a>  Sort lines in region numerically by the _ARGth_ field of each line.
  - The field may begin with "0x" or "0" for hexadecimal and octal values
- **Sort Fold Case** - (_**unbound**_):<a id="sort-fold-case"></a>  Toggle whether alphabetic case affects the sort order.
  - If called with an argument, show current value without changing it
- **Reverse Region** - (_**unbound**_):<a id="reverse-region"></a>  Reverse the order of lines in a region

</details>

<details open><summary><b>Search and Replace</b></summary>

Enhances the incremental search commands and adds additional search and replace commands. Each search command has a history list (implemented as a ring buffer) traversed by **M-n** and **M-p** (or **DOWN_ARROW** and **UP_ARROW**).  Wrapped searches are denoted by an asterisk in the command prompt.
- In general, the search and replace commands support the following:
  - **M-c** - Toggle the case sensitivity of the i-search
  - The following sub-commands are supported when entering the search or query string:
    - **C-w** - Yanks the next word from the buffer onto end of the search string and search for result
    - **C-y** - Yanks the rest of line onto the end of the search string and search for result
    - **M-y** - Yanks the last killed text onto end of the search string and search for result
    - **C-M-w** - Delete one character from the end of the search string and search for result
    - **C-M-y** - Yank one character from current position and search for result
    - **C-q** - Quotes a control character to search for it.
    - **C-j** - Adds an end of line for matching
    - **C-g** - While searching or when search has failed cancels the input back to what has been found successfully.
    - **C-g** - When search is successful aborts and moves back to the starting point.
- **I-Search forward** - (_**C-s**_):<a id="i-search-forward"></a>  Incremental search forward
- **Regexp I-Search forward** - (_**C-M-s**_):<a id="regexp-i-search-forward"></a>   Incremental search forward for a regular expression.
- **I-Search backward** - (_**C-r**_):<a id="i-search-backward"></a>   Incremental search backward
- **Regexp I-Search backward** - (_**C-M-r**_):<a id="regexp-i-search-backward"></a>  Incremental search backward for a regular expression.
<br/>

**Replacement Commands** - These differ from Emacs behavior by incrementally searching for the search-string as it is entered. If the GNU-style yank **Emacs+** preference is set (default) then **C-y** and **M-y** will yank and yank-pop respectively onto sear\
ch string
- **Replace String** - (_**unbound**_):<a id="replace-string"></a>  Replace occurrences of search-string after point with replacement string.
- **Replace Regexp** - (_**unbound**_):<a id="replace-regexp"></a>  Replace occurrences of (regular expression) search-string after starting point with (substitution expression) replacement string.
- **Query Replace** - (_**M-%**_):<a id="query-replace"></a>  Replace some occurrences of query-string after starting point with replacement-string.
- **Query Replace Regexp** - (_**C-M-%**_):<a id="query-replace-regexp"></a>  Replace some occurrences of (regular expression) query-string after starting point with (substitution expression) replacement string.
  - As each match is found, the user must type a character saying what to do with it.  Supported characters are:
    - `[SPACE]` or y to replace one match
    - `[DEL]` or n to skip to next
    - `[RET]` or q to exit
    - **.** (period) to replace one match and exit
    - **,** (comma) to replace one match but not move point immediately
    - **!** (bang) to replace all remaining matches with no more questions

Replace commands preserve case in each match if the search-string has no uppercase letters. (Preserving case means that if the string matched is all caps, or capitalized, then its replacement is uppercased or capitalized.)

</details>

<details open><summary><b>Transpositions</b></summary>

All the transposition commands support negative _**C-u**_ to transpose in the opposite direction. And all (except for _**C-t**_) support _**C-u 0**_ to transpose their elements between point and mark.
- **Transpose Characters** - (_**C-t**_):<a id="transpose-characters"></a>    Interchange characters around point
  - When point is at the end of a line, and _**C-t**_ is invoked without argument, it exchanges the previous two characters.
  - _NB_: the key binding for Transpose Characters, (_**C-t**_) overrides the _Eclipse_ command _open hierarchy_ (which is rebound to _**C-[**_).
- **Transpose Words** - (_**M-t**_):<a id="transpose-words"></a>  Interchange words around point, leaving point at end of them.
- **Transpose Lines** - (_**C-x**_, _**C-t**_):<a id="transpose-lines"></a>  Exchange current line and previous line, leaving point after both.
- **Transpose Sexps** - (_**C-M-t**_):<a id="transpose-sexps"></a>  Interchange balanced expressions around point, leaving point at end of them.
- **Transpose Paragraphs** - (_**unbound**_): Interchange paragraphs around point, leaving point at the end of them.

</details>

<details open><summary><b>Case Conversion</b></summary>

All the case conversion commands support _**M--**_ (i.e. _**M-`<minus>`**_) to case convert the immediately preceding word without moving the cursor.
- **Capitalize** - (_**M-c**_):<a id="capitalize"></a>  Capitalize the selected region or the following word
- **Lowercase** - (_**M-l**_):<a id="lowercase"></a>  Lower case the selected region or the following word
- **Uppercase** - (_**M-u**_):<a id="uppercase"></a>  Upper case the selected region or the following word

</details>

<details open><summary><b>Paragraph Commands</b></summary>

- **Forward Paragraph** - (_**M-}**_):<a id="forward-paragraph"></a>  Move forward to end of paragraph
- **Backward Paragraph** - (_**M-{**_):<a id="backward-paragraph"></a>  Move backward to start of paragraph
- **Mark Paragraph** - (_**M-h**_):<a id="mark-paragraph"></a>  Select forward one paragraph
- **Transpose Paragraphs** - (_**unbound**_):<a id="transpose-paragraphs"></a>  Interchange the current paragraph with the next one
  - If called with positive _**C-u**_, moves the current paragraph forwards
  - If called with negative _**C-u**_, moves it backwards.
  - If called with _**C-u 0**_, exchanges the current paragraph with the one containing the mark.

</details>

<details open><summary><b>Space Handling</b></summary>

- **Back To Indent** - (_**M-m**_):<a id="back-to-indent"></a>  Move point to first non-whitespace character on the line
- **Delete Blank Lines** - (_**C-x C-o**_):<a id="delete-blank-lines"></a>
  - On blank line, delete all surrounding blank lines, leaving just one
  - On isolated blank line, delete that one
  - On non-blank line, delete any immediately following blank lines
- **Delete Horizontal Space** - (_**M-\\**_):<a id="delete-horizontal-space"></a>  Delete all tabs and spaces from around the cursor
- **Just One Space** - (_**M-`[SPACE]`**_):<a id="just-one-space"></a>  Delete all spaces and tabs around the cursor, leaving one space
- **Split Line** - (_**C-M-o**_):<a id="split-line"></a>  Split current line, moving portion beyond point vertically down
- **Delete Indentation** - (_**M-^**_):<a id="delete-indentation"></a>  Join this line to previous line and fix up the whitespace at the join
  - If called with _**C-u**_, then join to the following line

</details>

<details open><summary><b>Indenting and Alignment</b></summary>

_Eclipse_ does not provide a way to reliably determine whether a given editor class has been configured to use tabs or spaces.  Therefore, **Emacs+** uses the setting of the default tabs preference setting (_Preferences> General> Editors> Text Editors> Insert spaces for tabs_) to determine the most likely appropriate behavior (_NB:_ different editors use different preferences - or even internal heuristics - when inserting tabs/spaces).

- **Align Regexp** - (_**unbound**_):<a id="align-regexp"></a>  Align the current region using an ad-hoc rule read from the minibuffer.
  - Prompts for the regexp to align with.  If no prefix _ARG_ was specified, you only need to supply the characters to be lined up and any preceding whitespace is replaced.
  - If a prefix arg is specified, the full regexp with parenthesized whitespace should be supplied; it will also prompt for which parenthesis group within regexp to modify, the amount of spacing to use, and whether or not to repeat the rule throughout the li\
ne.
- **Indent Rigidly** - (_**C-x `[TAB]`**_):<a id="indent-rigidly"></a>  Indent all lines starting in the region sideways by _ARG_ columns (default 1)
  - You can remove all indentation from a region by giving a large negative _ARG_.
- **Indent For Tab** - (_**unbound**_):<a id="indent-for-tab"></a>  Indent line or region in the proper way for the current major mode
  - This command is not bound to `[TAB]` by default as **Emacs+** tries not to rebind fundamental keys, particularly when a key like `[TAB]` is overloaded within _Eclipse_ and rebinding may interfere with this overloading (e.g. tabbing through method arguments during content assist).  However, it can be bound to `[TAB]` on the keys preference page using the dropdown next to the Binding: key field entry. (Ensure that the When: field is set to Editing Text, so that the binding doesn't override the behavior of `[TAB]` in other contexts.)
  - The command uses heuristics to invoke the most likely indent command (if one can be found) for a given editor; else inserts tabs (or the equivalent spaces as described below).  It should not be bound to _**C-i**_, as that will result in a no-op.
  - If called with _**C-u**_, then insert tabs or spaces at the beginning of the region and on each following line of the region.

</details>

<br>

 [◀️ Invocation](Command-Invocation) 
 &nbsp;&nbsp; [![Docs](https://github.com/user-attachments/assets/6e0e8f98-df1e-4005-a624-129a03728373)](EmacsPlus) &nbsp;&nbsp;  [Advanced Commands ▶️](Advanced-and-Extended-Commands)

</div>
