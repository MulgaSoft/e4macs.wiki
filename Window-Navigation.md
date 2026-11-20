<details open><summary><b>Buffer Switching Commands</b></summary>

- **Switch To Buffer** - (_**C-x b**_):<a id="switch-to-buffer"></a>  Activate current text editor and prompt for a buffer to switch to.  Replaces the _Eclipse_ version with a minibuffer based implementation that provides:
  - Defaulting to the previous editor buffer
  - Buffer completion - typing _**C-x b `[SPACE]`**_ or _**C-x b `[TAB]`**_ will bring up the complete set of buffers
  - _**C-x b \<some characters\>`[SPACE]`**_ or _**`[TAB]`**_ will bring up the buffer completions of _**\<some characters\>**_
  - Accepts wild cards (**?** and __*__) as well as simple regex strings
  - A ring buffer containing the complete set of buffers in activation order for use with _**M-n**_ and _**M-p**_ (or _**M-`[DOWN_ARROW]`**_ and _**M-`[UP_ARROW]`**_).
  - ISearching - (_**C-s**_, _**C-r**_): When in _**Switch To Buffer**_, entering _**C-s**_ or _**C-r**_ will enter _i-search_ mode.  Characters entered will be searched for within the buffer list and the first (or last) match is displayed in the prompt area.  A subsequent _**C-s**_ or _**C-r**_ will display the next (or previous) match in the list.  `[RET]` will switch to the buffer currently displayed in the prompt area and exit **Switch To Buffer**.  Select _**C-g**_ to exit _i-search_ mode.
- **Other Window** - (_**C-x o**_):<a id="other-window"></a>  Select another editor window in cyclic order
  - Cycle through the active window in each stack if windows have been split
  - Else, cycle through windows by their order in the current stack
- **Switch To Buffer Other Window** - (_**C-x 4 b**_):<a id="switch-to-buffer-other-window"></a>  Select the buffer shown in the minibuffer in another window
- **Display Buffer Other Window** - (_**C-x 4 c-o**_):<a id="display-buffer-other-window"></a>  Display the buffer shown in the minibuffer in another window without selecting it
- **Open Declaration Other Window** - (_**C-x 4 .**_):<a id="open-declaration-other-window"></a>  Open declaration of the element under point in another window stack


</details>

<details open><summary><b>Split Window Behavior</b></summary>

These commands adapt the **Emacs** notion of window splitting to the _Eclipse_ editor stack.
[_NB:_ The **other-window** commands can cause some title/window flicker, especially if the editor area is not maximized.]

- **Split Window Horizontally** - (_**C-x 2**_):<a id="split-window-horizontally"></a>  Split the editor stack horizontally and put the current editor below the others
  - When the _Split current editor ..._ **Emacs+** preference is checked (default), the current editor is split and placed below itself
- **Split Window Vertically** - (_**C-x 3**_):<a id="split-window-vertically"></a>  Split the editor stack vertically and put the current editor beside the others
  - When the _Split current editor ..._ **Emacs+** preference is checked (default), the current editor is split and placed beside itself
- **Join Other Window** - (_**C-x 1**_):<a id="join-other-window"></a>  Join a previously split editor window to the (upper left) editor stack
  - When the split editor preference is checked (default), duplicate instances of the editor are closed
- **Deactivate Window** - (_**C-x 0**_):<a id="deactivate-window"></a>   Remove split editor window from the display
- **Enlarge Window** - (_**C+x `}`**_):<a id="enlarge-window"></a>  Make selected window larger
- **Shrink Window** - (_**C+x `{`**_):<a id="shrink-window"></a>  Make selected window smaller
- **Balance Windows** - (_**C+x +**_):<a id="balance-windows"></a>  Make windows same height or width in selected frame
- **Scroll Other Window** - (_**C-M-v or M-`[PageDown]`**_):<a id="scroll-other-window"></a>   Scroll the other window near full screen
- **Scroll Other Window Down** - (_**M-`[PageUp]`**_):<a id="scroll-other-window-down"></a>   Scroll the other window down near full screen
- **Begin Other Window** - (_**M-`[Home]`**_):<a id="begin-other-window"></a>   Go to the beginning of the buffer in the other window
- **End Other Window** - (_**M-`[End]`**_):<a id="end-other-window"></a>   Go to the end of the buffer in the other window
- **Recenter Other Window** - (_**M-`[Insert]`**_):<a id="recenter-other-window"></a>   Center point in the other window

</details>

<details open><summary><b>Frame Commands</b></summary>

- **Make Frame** - (_**C-x 5 2**_):<a id="make-frame"></a>  Make a new frame using the current buffer
  - When the _Split current editor ..._ **Emacs+** preference is checked (default), the current editor is split and moved to a new frame
  - The **Emacs+** preferences _Initial/Default split frame rectangles_ (when not 0,0,0,0) specify where to place the first/subsequent frames
  - [_NB:_ _Eclipse_ always forces detached frames to be in front of the workbench window when overlapped]
- **Join Frame** - (_**C+x 5 0**_):<a id="join-frame"></a>  Join current frame to the main frame
- **Join Other Frames** - (_**C+x 5 1**_):<a id="join-other-frames"></a>  Join all frames to the main frame
- **Other Frame** - (_**C+x 5 o**_):<a id="other-frame"></a>  Activate the next editor frame
- **Switch to Buffer Other Frame** - (_**C+x 5 b**_):<a id="switch-to-buffer-other-frame"></a>  Select buffer in another frame
- **Display Buffer Other Frame** - (_**C+x 5 C+o**_):<a id="display-buffer-other-frame"></a>  Display Buffer in another Frame

</details>


<br>

  [◀️ Advanced Commands](Advanced-Editing-Commands) &nbsp;&nbsp; [![Docs](https://github.com/user-attachments/assets/6e0e8f98-df1e-4005-a624-129a03728373)](EmacsPlus)  &nbsp;&nbsp; [Miscellaneous ▶️](Miscellaneous)