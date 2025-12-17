# Command Modes

Creative Tools – Electronics Inventory Manager is designed around a **mode-based command-line architecture**.  
Rather than operating as a flat list of commands, the application transitions between **distinct operational contexts (modes)**, each with its own scope and behavior.

This design improves clarity, extensibility, and user feedback while keeping the interface lightweight.

---

## What Is a Command Mode?

A **command mode** is a temporary operational state in which:

- The application context changes
- Input is interpreted differently
- Only a specific subset of actions is valid
- The prompt visually reflects the active mode

Modes allow the program to guide the user step-by-step instead of requiring complex single-line commands.

---

## Default Mode (Main Context)

When the application starts, it enters the **default mode**.

In this mode:
- The user interacts with the core interface
- High-level actions are available
- The application waits for instructions to transition into another mode

This mode acts as the central hub of the program.

---

## Specialized Modes

Certain actions transition the application into **specialized modes**.  
Each specialized mode is designed for a **single responsibility**, such as:

- Browsing available functionality
- Working with stored data files
- Creating or removing resources

While inside a specialized mode:
- The command prompt changes to indicate the active context
- Input validation becomes stricter
- Actions unrelated to the active task are intentionally restricted

---

## Mode Entry and Exit

Modes are entered explicitly and exited deliberately.

Key characteristics:
- Only one mode can be active at a time
- Exiting a mode always returns the user to the previous context
- Exiting does **not** terminate the application unless explicitly requested

This ensures predictable navigation and prevents accidental termination or data loss.

---

## Error Handling Inside Modes

Each mode implements its own error-handling logic.

If invalid input is detected:
- The application displays a contextual warning
- Simple and General Guidance is provided to recover gracefully

This avoids crashes and improves usability, especially during development and testing.

---

## Prompt and Visual Feedback

The active mode is visually reflected through:
- ANSI color formatting
- Prompt structure changes
- Context-specific messaging

These visual cues help users immediately understand:
- Where they are in the application
- What type of input is expected
- Whether an operation succeeded or failed

---

## Why a Mode-Based Design?

This architectural decision was made to:

- Keep the interface simple and readable
- Avoid overly complex command syntax
- Enable future expansion without breaking existing behavior
- Lay the groundwork for more advanced workflows (e.g. inventory manipulation)

As the project evolves, additional modes can be introduced without redesigning the core loop.

---

## Development Status Note

The mode system is actively evolving.  
Behavior, naming, and internal logic may change as the application progresses beyond its development phase.

For concrete command usage, refer to the **Command Reference** page.  
For future plans, see the **Roadmap**.
