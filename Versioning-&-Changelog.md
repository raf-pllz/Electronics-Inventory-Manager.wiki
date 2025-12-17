# Versioning & Changelog

This project follows a **simple two-part versioning scheme** designed to reflect its current development status and future evolution.

---

## Version Formats

### Development Builds (Not Intended for End Users)

```
X.YDev
```

Development builds are used internally and during active feature development.  
They may be unstable, incomplete, or subject to breaking changes without notice.

---

### User-Ready Builds

```
X.Y
```

User-ready builds indicate a more stable state of the software intended for general use.

---

## Version Number Meaning

### `X` — Major Version

The **X value** represents the **major version** of the project.

It is incremented when:
- Core architecture changes
- Fundamental behavior is modified
- Backward compatibility is broken
- The project reaches a major development milestone

A change in `X` signals a significant evolution of the application.

---

### `Y` — Minor Version

The **Y value** represents the **minor (incremental) version**.

It is incremented when:
- New commands or modes are added
- Existing features are extended or improved
- Internal refactoring occurs without breaking compatibility
- Usability or interface improvements are made

Incrementing `Y` reflects ongoing development within the same major version.

---

## Changelog

All notable changes between versions are documented in:

```
CHANGELOG.md
```

Each version increment corresponds to a detailed changelog entry describing:
- Added functionality
- Modified behavior
- Removed or deprecated features
- Internal improvements

---

## Stability Notice

Development versions (`*Dev`) are **not guaranteed to be stable**, may change frequently, and are **not recommended for production or critical use**.

User-ready versions (`X.Y`) represent a more reliable state but may still evolve as the project matures.
