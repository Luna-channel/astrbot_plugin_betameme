# Default Memes

Put bundled default memes here. They will be copied to AstrBot's official plugin data directory on first startup.

Example:

```text
default_memes/happy/example.png
default_memes/sad/example.gif
```

Only supported image files are copied: `.jpg`, `.jpeg`, `.png`, `.gif`, `.webp`.
Existing files in the data directory are never overwritten. Defaults are auto-imported only once on first startup; use `/betameme default restore` to import them again.
