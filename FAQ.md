# FAQ

### Prompt timing isn't working
Check in your `.bashrc` that the `$PROMPT_COMMAND` variable is not set, or else prompt will not be available, or at least last command timing will fail. If you must set it or use a add-on that sets it, make sure to set `$PROMPT_COMMAND` before you source Liquidprompt to avoid history and timing issues. Do not export `$PROMPT_COMMAND`.