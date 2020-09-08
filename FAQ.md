# FAQ

### Prompt timing isn't working
Check in your `.bashrc` that the `$PROMPT_COMMAND` variable is not set, or else prompt will not be available, or at least last command timing will fail. If you must set it or use a add-on that sets it, make sure to set `$PROMPT_COMMAND` before you source Liquidprompt to avoid history and timing issues. Do not export `$PROMPT_COMMAND`.

### Sensors throw an error each prompt
You see an error something like this:
```
ERROR: Can't get value of subfeature temp1_input: Can't read
```
If you run `sensors -u`, you would see the same error in the middle of the output somewhere.

We are often asked why we don't completely silence this error (see issue [#445](https://github.com/nojhan/liquidprompt/issues/445) and linked issues). We can't suppress errors that users need to know about, and while this one can be safely ignored sometimes, for some errors that is not the case.

If you can't remove or fix the offending physical device, there are two options to fix. The easy fix is to install and use `acpi` instead.

The other option is to teach `lm-sensors` to ignore the specific broken sensor. From [this comment](https://github.com/nojhan/liquidprompt/issues/445#issuecomment-414130584):

> For iwlwifi-virtual-0 virtual device do the following:
> 
> Write a file /etc/sensors.d/iwlwifi with the following contents
> 
>     chip "iwlwifi-virtual-*"
>         ignore temp1
> 
> Change iwlwifi-virtual- into anything else that throws errors when running sensors -u.

See `man 5 sensors.conf` for more information on configuring `lm-sensors`.