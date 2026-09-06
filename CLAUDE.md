# CLAUDE.md

This is the Photosphere wiki, published on GitHub. It is the user manual.

The reader wants to use Photosphere: install it, point it at their photos, get them back. They will never see the source.

- Write what the software does and how to use it. Not why the code is that way, not why it changed, not what it used to do.
- Leave out anything a user cannot see: function and file names from the source, tests, harnesses, emulators, deploy scripts, CI, and anything under `docs/plans/`.
- Say where a thing is, not where it is not. "The list of recent databases is not stored here" leaves the reader nowhere; name the file that holds it instead.
- Do not write something trivially true. "Can be written from outside the app" is true of every file on a disk.
- Never mention or encourage editing Photosphere's files by hand. Document what a setting does and let the app write it. Anything that exists only to help someone hand-edit, such as where a key has to sit in a TOML file, goes too.
- Read the code before describing behaviour, and change the wiki in the same piece of work that changes the behaviour. A page describing the previous version is worse than no page.
- When you add a config key, the fields table, the example and any other page mentioning it all have to agree.
- Never invent a real bucket name, account or key, even in an example.
- This is a separate git repository. Do not commit or push here unless I ask in that message.
