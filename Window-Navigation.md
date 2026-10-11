<details><summary><b>Buffer Switching Commands</b></summary>

- **Switch To Buffer** (_**Ctrl-X B**_): Activate current text editor and prompt in the minibuffer for a buffer to which to switch.  Replaces Eclipse version with minibuffer based implementation that provides:
  - Defaulting to the previous editor buffer
  - Buffer completion - typing _**Ctrl-X B<SPACE>**_ or _**Ctrl-X B<TAB>**_ will bring up the complete set of buffers
  - _**Ctrl-X B<some characters><SPACE>**_ or _**<TAB>**_ will bring up the buffers completions of _**<some characters>**_
  - Accepts wild cards (**?** and __*__) as well as simple regex strings
  - A ring buffer containing complete set of buffers in activation order for use with _**Alt-DOWN_ARROW**_ and _**Alt-UP_ARROW**_.
  - Search For Buffer (_**Ctrl-S**_, _**Ctrl-R**_): When in Switch To Buffer, entering _**Ctrl-S**_ or _**Ctrl-R**_ will enter _i-search_ mode.  Characters entered will be searched for within the buffer list and the first (or last) match is displayed in the prompt area.  A subsequent _**Ctrl-S**_ or _**Ctrl-R**_ will display the next (or previous) match in the list.  <CR> will switch to the buffer currently displayed in the prompt area and exit **Switch To Buffer**.  Select _**Ctrl-G**_ to exit _i-search_ mode.
- **Other Window** (_**Ctrl-X O**_): Select another editor window in cyclic order
  - Cycle through the active window in each stack if windows have been split
  - Else, cycle through windows by their order in the current stack
- **Switch To Buffer Other Window** (_**Ctrl-X 4 B**_): Select the buffer shown in the minibuffer in another window
- **Display Buffer Other Window** (_**Ctrl-X 4 Ctrl-O**_): Display the buffer shown in the minibuffer in another window without selecting it
- **Open Declaration Other Window** (_**Ctrl-X 4 .**_): Open declaration of the element under point in another window stack


</details>
<br>

  [◀️ Advanced Commands](Advanced-and-Extended-Commands) &nbsp;&nbsp; [![Docs](https://github.com/user-attachments/assets/6e0e8f98-df1e-4005-a624-129a03728373)](EmacsPlus)  &nbsp;&nbsp; [Miscellaneous ▶️](Miscellaneous)