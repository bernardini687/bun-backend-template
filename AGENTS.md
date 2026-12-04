# Code quality

- Finish on a green `bun run check`, the same gate CI runs; it typechecks too, via oxlint.
  Run `bun run fix` first to clear formatting and autofixable lint.
- Make the code satisfy the rules as configured: leave the config as it is, and add no ignore
  patterns or disable comments. If you think one earns its place, ask first; if you can't ask,
  call it out in your final message.
- Comment sparingly, only to say what the code can't. Comments describe the code as it is; what
  you changed belongs in the commit message.
