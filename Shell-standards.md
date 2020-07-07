WIP

### IFS
Always set a local `IFS` when doing something that references it. Never assume that the user or Liquidprompt has a sane `IFS` set.

If running a `for` loop on the output of a command, like
```bash
for temp in $(sensors -u); do
  ...
```
you should set a local beforehand like `local IFS=$'\n'`.