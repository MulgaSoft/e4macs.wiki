<details><summary><b>Buffer Switching Commands</b></summary>

- **Switch To Buffer** (_**C-x b**_): Activate current text editor and prompt for a buffer to switch to.  Replaces the _Eclipse_ version with a minibuffer based implementation that provides:
  - Defaulting to the previous editor buffer
  - Buffer completion - typing _**C-x b `<SPACE>`**_ or _**C-x b `<TAB>`**_ will bring up the complete set of buffers
  - _**C-x b \<some characters\>`<SPACE>`**_ or _**`<TAB>`**_ will bring up the buffer completions of _**\<some characters\>**_
  - Accepts wild cards (**?** and __*__) as well as simple regex strings
  - A ring buffer containing the complete set of buffers in activation order for use with _**M-n**_ and _**M-p**_ (or _**M-`<DOWN_ARROW>`**_ and _**M-`<UP_ARROW>`**_).
  - ISearching (_**C-s**_, _**C-r**_): When in _**Switch To Buffer**_, entering _**C-s**_ or _**C-r**_ will enter _i-search_ mode.  Characters entered will be searched for within the buffer list and the first (or last) match is displayed in the prompt area.  A subsequent _**C-s**_ or _**C-r**_ will display the next (or previous) match in the list.  `<CR>` will switch to the buffer currently displayed in the prompt area and exit **Switch To Buffer**.  Select _**C-g**_ to exit _i-search_ mode.
- **Other Window** (_**C-x o**_): Select another editor window in cyclic order
  - Cycle through the active window in each stack if windows have been split
  - Else, cycle through windows by their order in the current stack
- **Switch To Buffer Other Window** (_**C-x 4 b**_): Select the buffer shown in the minibuffer in another window
- **Display Buffer Other Window** (_**C-x 4 c-o**_): Display the buffer shown in the minibuffer in another window without selecting it
- **Open Declaration Other Window** (_**C-x 4 .**_): Open declaration of the element under point in another window stack


</details>
<br>

  [◀️ Advanced Commands](Advanced-and-Extended-Commands) &nbsp;&nbsp; [![Docs](https://github.com/user-attachments/assets/6e0e8f98-df1e-4005-a624-129a03728373)](EmacsPlus)  &nbsp;&nbsp; [Miscellaneous ▶️](Miscellaneous)