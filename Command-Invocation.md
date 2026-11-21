<details open><summary><b>Invoking Commands by their Names</b></summary>

**Emacs+** provides the ability to execute an arbitrary _Eclipse_ command from the keyboard. The status area is used as the minibuffer in a way similar to incremental find.  Command completion is available.

- **Execute Extended Command** - (_**M-x**_):<a id="execute-extended-command"></a> _aka **Meta-x**_ Reads a command name from the minibuffer (with completion & wildcards) and executes it.  The status area is used as the minibuffer.  Entering `[TAB]` or `[SPACE]` in the minibuffer displays the set of possible completions in a pop-up.  As with most minibuffer commands in **Emacs+**, a history ring buffer is available with _**M-x**_. Command names follow the Emacs convention of words separated by hyphens (in the case of multiple commands with the same name - [see Command Categories](#category-anchor) - a number is appended to make the name unique).
  - The set of commands available in a particular context is determined by:
    - the current editor
    - the selection state (for some commands)
    - the set of command categories in force
  - Also:
    - commands must have a handler and be enabled
    - commands must not have any required arguments\
    (_NB: Many useful editing commands obtain the selected text once the command is invoked, not as an argument._)
    - Not all commands that the _Eclipse_ command service makes available at a given point necessarily have an effect.
  <br>

  - **Mouse** - The completions pop-up provides hover text for each command.  Double clicking on a command invokes it.
  - **Searching for a Command** - (_**C-s**_, _**C-r**_): when in execute-extended-command, entering _**C-s**_ or _**C-r**_ will enter _isearch mode_.  Characters entered will be searched for within the completions list and the first (or last) match is displayed in the prompt area.  A subsequent _**C-s**_ or _**C-r**_ will display the next (or previous) match in the list.  `[RET]` will execute the command currently displayed in the prompt area and exit execute-extended-command.  Select _**C-**_ to exit _isearch mode_.
  - **Wildcards** - _**M-x**_ provides simple wildcarding to assist in locating the desired command. Invoking completion on a string with wildcards will pop up the set of all matching commands and replace the minibuffer text with their initial substring (which may be the empty string).
For those so inclined, regular expressions are supported as well.
The wildcard characters are __\*__ and **?** and have their usual meaning:
    - __\*__ any character zero or more times
    - __?__ any character once

**Command Categories** - In _Eclipse_, commands are associated with categories.<a name="category-anchor"></a>  In the context of text editing some categories are more useful than others. Therefore _**M-x**_ uses an initial set of _Eclipse_ categories to constrain the entries in the completion pop-up. The set of categories is configurable on the **Emacs+** preference page.  If you have loaded additional plugins that you want access to via _**M-x**_, be sure to include their category in your category set.
  - In cases where multiple categories provide commands with the same name, the unique identifier, along with any provided documentation, can be determined using the hover text or via the command help.
  - To enable _**M-x**_'s execution of a named keyboard macro, the _Emacs+ Keyboard Macros_ category must be present in the _Preferences_ categories list.  If it is not, select _`New`_ and add it from the category list pop-up.</details>

<details open><summary><b>Command Arguments</b></summary>

- **Universal-Argument** - (_**C-u**_):<a id="universal-argument"></a> Reads a numeric argument for the following command.  The universal argument is applicable to text and most movement and text editing commands.  Note that _**C-u**_ may also be followed by an _**M-x \<command\>**_.

    - Digits or minus sign following _**C-u**_ make up the numeric argument
    - _**C-u**_ following the digits or minus sign ends the argument
      - Since here _**C-u**_ terminates the prefix argument, the next keystroke begins the command that you want to execute which, if it is a digit, will insert it \<arg\> times instead of being interpreted as a count
    - _**C-u**_ without digits or minus sign provides 4 as the argument
    - Repeating _**C-u**_ without digits or minus sign multiplies the argument by 4 each time

* Digit **Universal Argument** - (_**M--, M-0, M-1, M-2, M-3, M-4, M-5, M-6, M-7, M-8, M-9, C-M--, C-M-0, C-M-1, C-M-2, C-M-3, C-M-4, C-M-5, C-M-6, C-M-7, C-M-8, C-M-9**_): <a id="digit-argument"></a>
  - **Emacs+** does not use a separate _**digit-argument**_ command, and instead uses these keys as a short cut for entering the initial digit of a **Universal Argument** call
  - These bindings support the subsequent entry of _**C-u**_ as described above
  - The additional _**C-\<num\>**_ arguments are available as part of the [_**Emacs+ Options**_](./Optional-Features#digit-argument2) feature.  They are not automatically included as they may interfere with other bindings already present in the base _Eclipse_

</details>
<details open><summary><b>Repeating Commands</b></summary>

- **Repeat** - (_**C-x z**_): <a id="repeat"></a> Repeats the most recently executed text editing command.  A repeated command uses the same arguments that were used before (e.g. _**C-u 20 C-d**_ deletes 20 characters; calling _**C-x z**_ immediately after, will delete 20 more).

    - If called with _**C-u \<num\>**_, the new argument is applied to the repeated command.
    - After repeat has been invoked with _**C-x z**_, subsequent invocations can be made with _**z**_ until a non-repeat command is typed.
      (_NB: There are separate keybindings for the initial and subsequent repeat which can (and must) be changed independently.  The **z** binding uses the special repeating context._)
</details>

<br>

<div align="left">

  [◀️ Basics](Basics)
 &nbsp;&nbsp; [![Docs](https://github.com/user-attachments/assets/6e0e8f98-df1e-4005-a624-129a03728373)](EmacsPlus) &nbsp;&nbsp;
  [Common Commands ▶️](Common-Editing-Commands)
</div>
