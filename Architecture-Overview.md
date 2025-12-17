# Command Reference

This page documents all commands currently available in **Creative Tools – Electronics Inventory Manager** as of the current development version.

---

## Global Commands

These commands are available at all times, regardless of the current mode.

### `/help`

```
/help
```

Displays a concise list of the most important and frequently used commands.

---

### `/about`

```
/about
```

Displays information about the software, including:
- Application name
- Current version
- Release date
- Author details

---

### `/commands`

```
/commands
```

Displays the full list of available commands in a paginated format.  
This command switches the application into **Commands Display Mode**.

While in this mode, additional navigation commands become available.

---

### `/quit`

```
/quit
```

Immediately terminates the application and closes the terminal session.

---

## Commands Display Mode

Activated by:

```
/commands
```

This mode allows the user to browse all available commands page by page.

### Mode-Specific Commands

#### `/ANYCOMMAND`

```
/ANYCOMMAND
```

Typing any valid command name while in Commands Display Mode will display usage information and contextual help for that specific command.

---

#### `/exit`

```
/exit
```

Exits Commands Display Mode and returns the user to the main command prompt.

---

## Open Mode

Activated by:

```
/open
```

### Description

Opens an existing `.json` file from the **Vault Directory** for reading or processing.

This command switches the application into **Open Mode**.

---

### Mode-Specific Commands

#### `/exit`

```
/exit
```

Exits Open Mode and returns to the main command prompt.

---

## Create Mode

Activated by:

```
/create
```

### Description

Creates a new `.json` file inside the **Vault Directory**.  
This mode is intended for initializing new inventory datasets.

---

### Mode-Specific Commands

#### `/exit`

```
/exit
```

Exits Create Mode and returns to the main command prompt.

---

## Purge Mode

Activated by:

```
/purge
```

### Description

Permanently removes a `.json` file from the **Vault Directory**.  
This operation is destructive and should be used with caution.

---

### Mode-Specific Commands

#### `/exit`

```
/exit
```

Exits Purge Mode and returns to the main command prompt.

---

## Notes

- Mode-specific commands are **only valid inside their respective modes**
- Attempting to use invalid commands will trigger a warning message
- Command behavior may evolve as the project progresses beyond development status
