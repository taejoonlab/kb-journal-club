# kb-journal-club

An LLM Wiki Obsidian vault for **journal club** paper notes. Each note summarizes a
paper presented or discussed in journal club, with structured notes in both languages.

## Structure

```
.
├── en/        # English notes
│   └── articles/
├── ko/        # Korean notes
│   ├── articles/
│   └── reviews/
├── extract/   # Consolidated extracted PDF text (git-tracked)
└── tools/     # Shared utilities (git submodule)
    └── git@github.com:taejoonlab/kb-tools.git
```

## Languages

The vault operates in two languages:
- **ko/** — Korean notes
- **en/** — English translations mirroring the same structure

Each original-research note follows a consistent format: Citation, Background, Key
Experiment Methods, Results, Perspective. Review notes (ko only) use Overview / Key
Topics / Key Findings / Perspective / Key References.

## Setup

1. Clone with submodules:
   ```bash
   git clone --recurse-submodules git@github.com:taejoonlab/kb-journal-club.git
   ```

2. Open the folder as an Obsidian vault.

3. (Optional) Enable the Obsidian Git plugin for auto-commit and sync.

## Tools

The `tools/` directory is managed as a separate submodule repository. It is excluded from
the Obsidian file explorer via `userIgnoreFilters` in `.obsidian/app.json`, but remains
under git version control.
