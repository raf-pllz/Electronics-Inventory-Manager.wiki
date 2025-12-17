# File System & Database

The application stores inventory data as JSON files.

## Database Directory

- Folder name: `Database/`
- Automatically created on startup
- Contains all `.json` inventory files

## File Rules

- Only `.json` files are accepted
- File extensions are validated
- Existing files cannot be overwritten during creation

## Future Plans

- Export mode (for backups or other use cases, to a user-specified directory)
- Import mode (for other database imports, from a user-specified directory)

---
