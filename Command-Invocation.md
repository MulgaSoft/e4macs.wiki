## General Command Information

<details><summary><b>Invoking Commands by their Names</b></summary>

**Emacs+** provides the ability to execute an arbitrary Eclipse command from the keyboard. The status area is used as the minibuffer in a way similar to incremental find.  Command completion is available.

* **Execute Extended Command** (_**Alt-X**_) _aka **Meta-X**_:  Reads a command name from the minibuffer (with completion & wildcards) and executes it.  The status area is used as the minibuffer.  Entering `<TAB>` or `<SPACE>` in the minibuffer displays the set of possible completions in a pop-up.  As with most minibuffer commands in Emacs+, a history ring buffer is available with _**Alt-X**_. Command names follow the Emacs convention of words separated by hyphens (in the case of multiple commands with the same name - [see Command Categories](#category-anchor) - a number is appended to make the name unique).
  - The set of commands available in a particular context is determined by:
    - the current editor
    - the selection state (for some commands)
    - the set of command categories in force
  - Also:
    - commands must have a handler and be enabled
    - commands must not have any required arguments\
    (_NB: Many useful editing commands obtain the selected text once the command is invoked, not as an argument._)
    - Not all commands that the Eclipse command service makes available at a given point necessarily have an effect.

  * **Wildcards** - _**Alt-X**_ provides simple wildcarding to assist in locating the desired command. Invoking completion on a string with wildcards will pop up the set of all matching commands and replace the minibuffer text with their initial substring (which may be the empty string).
For those so inclined, regular expressions are supported as well.
The wildcard characters are __\*__ and **?** and have their usual meaning:
    - __\*__ any character zero or more times
    - __?__ any character once

  * **Mouse** - The completions pop-up provides hover text for each command.  Double clicking on a command invokes it.
  * **Searching for a Command** - (_**Ctrl-S**_, _**Ctrl-R**_): When in execute-extended-command, entering _**Ctrl-S**_ or _**Ctrl-R**_ will enter _i-search mode_.  Characters entered will be searched for within the buffer list and the first (or last) match is displayed in the prompt area.  A subsequent _**Ctrl-S**_ or _**Ctrl-R**_ will display the next (or previous) match in the list.  `<CR>` will execute the command currently displayed in the prompt area and exit execute-extended-command.  Select _**Ctrl-**_ to exit _i-search mode_.

**Command Categories** - In Eclipse, commands are associated with categories.<a name="category-anchor"></a>  In the context of text editing some categories are more useful than others. Therefore _**Alt-X**_ uses an initial set of Eclipse categories to constrain the entries in the completion pop-up. The set of categories is configurable on the **Emacs+** preference page.  If you have loaded additional plugins that you want access to via _**Alt-X**_, be sure to include their category in your category set.  
\
In cases where multiple categories provide commands with the same name, the unique identifier, along with any provided documentation, can be determined using the hover text or via the command help.  
\
To enable _**Alt-X**_'s execution of a named keyboard macro, the _Emacs+ Keyboard Macros_ category must be present in this list.  If it is not, select _`New`_ and add it from the category list pop-up.</details>

<details><summary><b>Command Arguments</b></summary>

* **Universal-Argument** (_**Ctrl-U**_) Reads a numeric argument for the following command.  The universal-argument is applicable to text and most movement and text editing commands.  Note that _**Ctrl-U**_ may be followed by an _**Alt-X**_ `<command>`.

    - Digits or minus sign following Ctrl-U make up the numeric argument
    - _**Ctrl-U**_ following the digits or minus sign ends the argument
    - _**Ctrl-U**_ without digits or minus sign provides 4 as the argument
    - Repeating _**Ctrl-U**_ without digits or minus sign multiplies the argument by 4 each time

* **Digit Argument** (_**Alt--, Alt-0, Alt-1, Alt-2, Alt-3, Alt-4, Alt-5, Alt-6, Alt-7, Alt-8, Alt-9, Ctrl-Alt--, Ctrl-Alt-0, Ctrl-Alt-1, Ctrl-Alt-2, Ctrl-Alt-3, Ctrl-Alt-4, Ctrl-Alt-5, Ctrl-Alt-6, Ctrl-Alt-7, Ctrl-Alt-8, Ctrl-Alt-9**_)
  - The **digit-argument** is used as part of the numeric argument for the following command
  - The _**C-\<num\>**_ arguments are available as part of the _**Emacs+ Options**_ feature.  They are not automatically included as they may interfere with other bindings already present in the base Eclipse.

</details>
<details><summary><b>Repeating Commands</b></summary>

* **Repeat** (_**Ctrl-X Z**_): Repeats the most recently executed text editing command.  A repeated command uses the same arguments that were used before (e.g. _**Ctrl-U 20 Ctrl-D**_ deletes 20 characters; calling _**Ctrl-X Z**_ immediately after, will delete 20 more).

    - If called with _**Ctrl-U \<num\>**_, the new argument is applied to the repeated command.
    - After repeat has been invoked with _**Ctrl-X Z**_, subsequent invocations can be made with _**Z**_ until a non-repeat command is typed.
      \[_NB: As Eclipse does not truly support programmatic dynamic rebinding, there are separate keybindings for the initial and subsequent repeat which can (and must) be changed independently.  The **Z** binding uses the special repeating context._\]
</details>
<details>
<summary><b>Getting Information about Commands and their Bindings</b></summary>

The following commands display their results in a Console window (except where noted). The optional bindings are present when the _**Emacs+ Options**_ feature is installed.
* **Apropos Command** (_Optional binding - **Ctrl-H A**_): Reads a string from the minibuffer and displays list of matching commands.
* **Describe Bindings** (_Optional binding - **Ctrl-H B**_): Shows a list of all currently active key bindings and the associated commands.
* **Describe Key Briefly** (_Optional binding - **Ctrl-H-C**_): Reads a key sequence from the minibuffer and displays the command name in the status bar.
* **Describe Command** (_Optional bindings - **Ctrl-H D**_, _**Ctrl-H F**_): Reads a command name from the minibuffer and displays information about it.
* **Describe Key** (_Optional binding - **Ctrl-H K**_): Reads a key sequence from the minibuffer and displays information about the associated command.
* **Describe Variable** (_Optional binding - **Ctrl-H V**_): Reads an **Emacs+** variable name from the minibuffer and displays information about it.
* **Emacs+ News** (_Optional binding - **Ctrl-H N**_): Display a history of user visible changes to **Emacs+**.
* **Where Is Command** (_Optional binding - **Ctrl-H W**_): Reads a command name from the minibuffer and displays just the key-binding information about it.
* **Describe Help Commands** (Optional binding - _**Ctrl-H ?**_): Provide help about the Emacs+ help commands.

</details>
<div align="left">

  [◀️ Basics](Basics)
 &nbsp;&nbsp; <img width="120" height="36" alt="smallest-greymulgasoft" src="https://github.com/user-attachments/assets/6e0e8f98-df1e-4005-a624-129a03728373" /> &nbsp;&nbsp;
  [Common Commands ▶️](Common-Editing-Commands)
</div>
