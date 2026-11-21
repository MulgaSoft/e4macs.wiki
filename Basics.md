**Emacs+** is a child key scheme of the _Eclipse_ provided **Emacs** scheme (which adds bindings for a number of the most basic movement and editing commands).  In general, only commands that are new to or extended in **Emacs+** are documented here.

In command bindings _**M**_ (_**Meta**_) key is typically the _**Alt**_ or _**ESC**_ key on most systems (or when the _MacCmd feature_ is loaded on a Mac, the _**Command**_ key, ); _**C**_ is, of course, _**Ctrl**_.  In editor windows, in most cases if the command binding starts with _**M(eta)**_, _**ESC**_ may be used instead.


<details open><summary><b>Kill Ring</b></summary>

The _kill ring_ expands the ability to retrieve killed text in the _Eclipse_ text editors beyond the most recent kill/copy. The _kill ring_ remembers recent line, region and word deletions (adjacent word deletions - forward or back - are collected into a single entry) as well as balanced expression (S-expression) deletions.  By default, word deletions are not copied to the system clipboard; but balanced expression deletions are.  The length of the _kill ring_ defaults to 30 entries.  These and other _kill ring_ behaviors can be modified on the preferences page.

- **Yank** - (_**C-y**_):<a id="yank"></a>  Insert the last stretch of killed text
  - If called with _**C-u**_ then restore the text from the kill ring, counting back from the most recent as 1
- **Yank Pop** - (_**M-y**_):<a id="yank-pop"></a> Replace a just-yanked stretch of killed text with a different stretch
- **Append Next Kill** - (_**C-M-w**_):<a id="append-next-kill"></a> If the following command is a kill command, append its text to the last killed text instead of starting a new entry on the kill ring
- **Rotate Yank Pointer** - (_**C-M-y**_):<a id="rotate-yank-pointer"></a> Rotate the yank pointer in the kill ring - displays a hint in the status bar
- **Browse Kill Ring** - (_**unbound**_):<a id="browse-kill-ring"></a> Browse the kill ring in the **Emacs+** console window.  The background is highlighted on alternate entries.
  - When the auto browse preference is checked, browse the kill ring on a Yank Pop when not preceded by a Yank
  - Supports the sub-commands:
      - **i** - insert
      - **y** - insert
      - `[SPACE]` - insert
      - `[RET]` - insert and quit** (activate text editor)
      - **n** - next entry
      - **p** - previous entry
      - **g** - refresh kill ring display
      - **q** - quit (activate text editor)
      - **U** - undo last operation in the text editor
</details>

<details open><summary><b>Mark Rings</b></summary>

When the _mark_ is set in a text buffer, the previous _mark_ (if any) is pushed onto the buffer-local _mark ring_.  Each buffer remembers up to sixteen previous locations of the _mark_.  Each time a buffer is visited (or re-visited), the first _mark_ that is set is added to the global _mark ring_ (which also has a length of sixteen) as long as the entry at the top of the global _mark ring_ is not from the same buffer. Several commands allow you to set _marks_ and move between _marks_ both locally and globally.

- **Set Mark Command** - (_**C-`[SPACE]`**_):<a id="set-mark-command"></a> Sets the _mark_ and activates it, pushing previous _mark_ to the _mark rings_
- **Push Mark** - (_**C-`[SPACE]` C-`[SPACE]`**_):<a id="push-mark"></a> Sets the _mark_ without activating it, pushing previous _mark_ to the _mark ring_
- **Pop To Mark** - (_**C-u C-`[SPACE]`**_): <a id="pop-to-mark"></a>Pop the next _mark_ from the _mark ring_ and move to it, saving previous _mark_ to the _mark ring_
- **Pop Global Mark** - (_**C-x C-`[SPACE]`**_):<a id="pop-global-mark"></a> Pop the next global _mark_ from the _mark ring_ and move to it
- **Rotate Global Mark** - (_**unbound**_):<a id="rotate-global-mark"></a> Like **Pop Global Mark**, but in the reverse direction
- **Exchange Point and Mark** - (_**C-x C-x**_):<a id="exchange-point-and-mark"></a> Swap _point_ and _mark_ and activate the selection (if necessary)
  - When called on a mouse (or other non-mark) selection, move _point_ and set _mark_, leaving it active

</details>
<details open><summary><b>Minibuffer</b></summary>


**Emacs+** uses the _Eclipse_ status line for the minibuffer.  As such, it does not support complex editing commands, although the plugin supports a few basic operations noted below. (As there is no cursor in the minibuffer, editing can be a little tricky.)  The commands discussed below are implemented directly in the minibuffer code, and do not use the normal _Eclipse_ command binding architecture (which means they cannot be changed by the user).  Also, in some cases their behavior is only an analog of the full behavior available in the text editors.  Most commands that use the minibuffer have their own history list (e.g. the _execute-extended-command_ history is distinct from the _isearch_ history), and most history lists will loop around automatically when their end is reached.
- **Previous History** - (_**M-p**_,  _**ESC p**_,  _**`[UP-ARROW]`**_): Populate the minibuffer with the previous entry from the history ring.
- **Next History** - (_**M-n**_,  _**ESC n**_,  _**`[DOWN-ARROW]`**_): Populate the minibuffer with the next entry from the history ring.
- **Execute** - (_**`[RET]`**_): Execute the command (if appropriate) and leave.
- **Exit** - (_**C-g**_,  _**C-]**_,  _**ESC ESC**_): Leave the minibuffer without execution. (The _isearch_ command family treats _**C-g**_ specially depending on the state when it is invoked - see the _isearch_ section in [Common Editing Commands](https://github.com/MulgaSoft/e4macs/wiki/Common-Editing-Commands).)
- **Edit**: the following commands are available for moving and editing within the minibuffer string (excluding any prompt):
  - _**C-a**_ Move to the beginning 
  - _**C-b**_ Move back one space
  - _**C-d**_ Delete one character after point
  - _**C-e**_ Move to the end
  - _**C-f**_ Move forward one space
  - _**C-k**_ Delete from point to the end
- **Completion**: For minibuffer commands that support completion (e.g. _**C-x b**_ (switch-to-buffer)), typing _`[SPACE]`_ or _`[TAB]`_ will pop-up a list of mouse selectable completions.
- **Searching**: Also, in commands that support completion, _**C-s**_ or _**C-r**_ will search for a substring in the set of completions.
- **Yanking**: Most minibuffers support yanking from the _kill ring_ into the minbuffer
  - _**C-y**_ Yanks the most recent entry from the _kill ring_ into the minibuffer
  - _**M-y**_ If preceded by a yank (_**C-y**_ or _**M-y**_) will replace the previous yank with the next entry in the _kill ring_

</details>

<details open><summary><b>Text Selection</b></summary>

**Emacs+** treats text selection as if _transient-mark-mode_ is always enabled. It modifies the motion keys (including: _**C-f, C-b, M-f, M-b, C-n, C-p, C-a, C-e, M-<, M->,**_ etc.) to extend the current selection when adjacent to an active selection or activated _mark_.
- **Set Mark Command** - (_**C-`[SPACE]`**_):<a id="set-mark-command2"></a> Sets the _mark_ and activates it, pushing previous _mark_ to the _mark rings_
- **Mark Paragraph** - (_**M-h**_):<a id="mark-paragraph2"></a> Select forward one paragraph
- **Mark Word** - (_**M-@**_):<a id="mark-word"></a> Select forward one word
- **Mark Sexp** - (_**C-M-`[SPACE]`**_):<a id="mark-sexp2"></a> Select forward one sexp (balanced expression)
- **Mark Whole Buffer** - (_**C-x h**_):<a id="mark-whole-buffer"></a> select entire buffer, putting _point_ at the beginning and _mark_ at the end
  - Corrects _Eclipse_ semantics of Select All
- **Keyboard Quit** - (_**C-g**_):<a id="keyboard-quit"></a>  deactivate the current selection (does not change _point_ or _mark_)
  - Corrects _Eclipse_ semantics

</details>
<details open><summary><b>Undo/Redo</b></summary>

Enhance the _Eclipse_ **Undo** operation to (partially) mimic the **Emacs** linkage of undo/redo.  When performing one or more undo commands any non-edit command, other than an undo command, breaks the sequence of undo commands.  Starting from that moment, the entire sequence of undo commands just performed acts as if placed onto the undo stack (i.e. they will be redone in sequence on subsequent undo commands).  Thus, you can redo changes you have undone by typing _**C-f**_ or any other command that has no important effect, and then using the undo command(s).  Note, however, that unlike **Emacs**, as soon as the document is altered other than by an undo/redo command, the redo stack is discarded (as shocking as this discard may sound, this is the normal _Eclipse_ behavior).
- **Undo+** - (_**C-\_**_, _**C-x u**_):<a id="undo+"></a> Undo some previous change(s)
   - Also bound to _**C-`/`**_ when the **Emacs+** [_Optional Feature_](./Optional-Features#undo+2) is installed
   - Enabled when the _Emacs-style undo_ preference is set (_default_) otherwise acts just as the unmodified _Eclipse_ undo command


</details>
<details open><summary><b>Recentering the Buffer</b></summary>

- **Recenter Top Bottom** - (_**C-l**_):<a id="recenter-top-bottom"></a> Enhance _Eclipse_ recenter to move current line to window center, top, and bottom, successively.
  - With no prefix argument, the first call redraws the frame and centers point vertically within the window.  Successive calls scroll the window, placing point on the top, bottom,  and middle consecutively.
  - If called with _**C-u**_, move current line to window-line specified by the argument.
- **Reposition Window** - (_**C-M-l**_):<a id="reposition-window"></a> Make the current definition visible (if possible, depending on the editor type).
  - If called with _**C-u**_, move point to the beginning of the definition.

</details>

<div align="left">

<br>

  [◀️ Install/Enable](Install-and-Enable) 
 &nbsp;&nbsp; [![Docs](https://github.com/user-attachments/assets/6e0e8f98-df1e-4005-a624-129a03728373)](EmacsPlus) &nbsp;&nbsp;
 [Command Invocation ▶️](Command-Invocation)

</div>
