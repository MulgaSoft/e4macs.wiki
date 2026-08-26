## General Command Information

<details><summary><b>Invoking Commands by their Names</b></summary>

**Emacs+** provides the ability to execute an arbitrary Eclipse command from the keyboard. The status area is used as the minibuffer in a way similar to incremental find.  Command completion is available. 

* **Execute-Extended-Command** (_**Alt-X**_) _aka **Meta-X**_:  Reads a command name from the minibuffer (with completion & wildcards) and executes it.  The status area is used as the minibuffer.  Entering `<TAB>` or `<SPACE>` in the minibuffer displays the set of possible completions in a pop-up.  As with most minibuffer commands in Emacs+, a history ring buffer is available with _**Meta-X**_. Command names follow the Emacs convention of words separated by hyphens (in the case of multiple commands with the same name - [see below](#category-anchor) - a number is appended to make the name unique).  
  - The set of commands available in a particular context is determined by:
    - the current editor  
    - the selection state (for some commands)  
    - the set of command categories in force
  - Also:
    - commands must have a handler and be enabled
    - commands must not have any required arguments\
    (_NB: Many useful editing commands obtain the selected text once the command is invoked, not as an argument._)
    - Not all commands that the Eclipse command service makes available at a given point necessarily have an effect.

  * **Wildcards** - _**Meta-X**_ provides simple wildcarding to assist in locating the desired command. Invoking completion on a string with wildcards will pop up the set of all matching commands and replace the minibuffer text with their initial substring (which may be the empty string).
For those so inclined, regular expressions are supported as well.
The wildcard characters are __\*__ and **?** and have their usual meaning:
    - __\*__ any character zero or more times
    - __?__ any character once

  * **Mouse** - The completions pop-up provides hover text for each command.  Double clicking on a command invokes it.
  * **Searching for a Command** - (_**Ctrl-S**_, _**Ctrl-R**_): When in execute-extended-command, entering _**Ctrl-S**_ or _**Ctrl-R**_ will enter _i-search mode_.  Characters entered will be searched for within the buffer list and the first (or last) match is displayed in the prompt area.  A subsequent _**Ctrl-S**_ or _**Ctrl-R**_ will display the next (or previous) match in the list.  `<CR>` will execute the command currently displayed in the prompt area and exit execute-extended-command.  Select _**Ctrl-**_ to exit _i-search mode_.

**Command Categories** - In Eclipse, commands are associated with categories.  In the context of text editing some categories are more useful than others. Therefore _**Meta-X**_ uses an initial set of Eclipse categories to constrain the entries in the completion pop-up. The set of categories is configurable on the **Emacs+** preference page.  If you have loaded additional plugins that you want access to via _**Meta-X**_, be sure to include their category in your category set. <a name="category-anchor"></a>In cases where multiple categories provide commands with the same name, the unique identifier, along with any provided documentation, can be determined using the hover text or the via the command help.\
To enable _**Meta-X**_'s execution of a named keyboard macro, the _Emacs+ Keyboard Macros_ category must be present in this list.  If it is not, select _New_ and add it from the category list pop-up.</details>