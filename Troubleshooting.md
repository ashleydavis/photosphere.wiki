For more detailed usage instructions, see the Getting Started guides for [CLI](Getting-Started-CLI) or [Desktop](Getting-Started-Desktop).

## "Command not found"
- Make sure the binary is executable (`chmod +x psi`)
- Check that it's in your PATH or use the full path to the binary

## "Cannot be opened" (macOS)
- Run `xattr -c ./psi` to remove quarantine attributes
- Make sure you downloaded the correct architecture (x64 vs arm64)

## "Tool not found" errors
- Install FFmpeg and ImageMagick, see [[Required-Tools]] for platform-specific instructions
- Make sure they're in your system PATH
- Run `psi tools` to diagnose tool detection issues

## Permission denied
- Make sure you have write permissions to the database directory
- Run with `sudo` only if absolutely necessary

## Bun segmentation fault
If running `psi` triggers a "Bun segmentation fault", it can be caused by using too many workers. Try limiting parallelism by setting workers to one:

```bash
psi <command> --workers=1
```

Replace `<command>` with the command you were running (e.g. `add`, `check`, `verify`, etc.).
