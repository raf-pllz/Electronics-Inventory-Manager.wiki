# Commands Reference

This document describes all available commands in **Creative Tools – Electronics Inventory Manager**, grouped by the context (mode) in which they are used.

---

## Global Commands

These commands are available at almost any time, regardless of the current mode.

- `/help`  
  Displays the most important and frequently used commands.

- `/about`  
  Displays information about the software, including version, release date, author, and repository links.

- `/commands`  
  Displays the complete list of available commands using a paginated view.

- `/quit`  
  Quits and closes the application.

---

## Commands Mode (`/commands`)

When inside **Commands Mode**, the following navigation commands are available:

- `/next`  
  Moves to the next page of the commands list.

- `/prev`  
  Moves to the previous page of the commands list.

- `/exit`  
  Exits Commands Mode and returns to the previous context.

### Command Help Shortcut

- `/ANYCOMMAND`  
  Typing any command name while in Commands Mode displays usage help for that specific command.

---

## Open Mode (`/open`)

Used to open an existing inventory file from the vault directory.

- `/open`  
  Enters Open Mode and prompts for a `.json` file name.

- `/exit`  
  Exits Open Mode without opening a file.

---

## Create Mode (`/create`)

Used to create a new inventory file in the vault directory.

- `/create`  
  Enters Create Mode and prompts for a new `.json` file name.

- `/exit`  
  Exits Create Mode without creating a file.

---

## Purge Mode (`/purge`)

Used to permanently delete an inventory file from the vault directory.

- `/purge`  
  Enters Purge Mode and prompts for the file to delete.

- `/exit`  
  Cancels the purge operation and exits Purge Mode.

---

## File Mode (Inside an Opened File)

When a `.json` inventory file is open, additional file-specific commands become available.

- `/add`  
  Adds a new object (component) to the currently opened inventory file.

- `/remove`  
  Removes an object from the current file.  
  Supports deletion by:
  - ID
  - Name

- `/view`  
  Views an item from the current file.  
  Supports search by:
  - ID
  - Name

- `/commands`  
  Displays the full command list while remaining inside File Mode.

- `/exit`  
  Exits the current sub-mode (add/remove/commands) and returns to File Mode.

### Contextual Help

- `/ANYCOMMAND`  
  Typing any command while in File Mode displays help information relevant to that command.

---

## Notes

- Commands are **context-aware**. Not all commands are available in every mode.
- `/exit` behavior depends on the current mode and always exits **one level up**.

---
