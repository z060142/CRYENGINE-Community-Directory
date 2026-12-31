# Adding an entry

1. Create `creators/<creator name>/` if it does not exist yet, with a `README.md` copied from another creator.
2. Add one file per entry, copied from an existing one. Leave out the rows that are not known or do not apply.
3. For large entries such as engine branches, add a `## What it changes` section below the table.
4. Run `uv run --no-project python build_index.py` to update the README, the creator pages and [TAGS.md](TAGS.md).

Needs [uv](https://docs.astral.sh/uv/getting-started/installation/). On Windows: `winget install astral-sh.uv`.

**Categories**

- **Engine branches**: complete customized versions of the engine
- **Feature patches**: changes to apply to the engine source, each adding or fixing one feature
- **Shaders**: shader files only, no engine source changes
- **Plugins**: engine or Sandbox plugins, including Python ones
- **Project templates**: game projects and templates to build your own game on
- **Code samples**: source code to learn from or adapt, not a ready-made plugin or project
- **Tools**: programs, apps and add-ons for other software (such as Blender) that run outside the engine
- **Documentation**: manuals, references and tutorials

**Notes**

- **Tags** say what an entry is about, not what kind of entry it is. Use as many as fit, and check [TAGS.md](TAGS.md) for existing ones first.
- **License** is `Not stated` when the author has not given one, which means permission to reuse has not been given.
- **First published** and **Last updated** are as of when the entry was last edited.
- Link to the original author's page rather than a re-upload. List a fork only if it has its own changes, and credit the original author.
