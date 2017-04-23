## Why is my text editor opening a new file "--" instead of the file I want?

Your program of choice (PoC) likely does not support the `--` flag.

The `--` flag tells most programs that everything following it is a filename. This is as security feature to prevent accidental application of flags when they are not wanted _(Example: `$EDITOR -- -V` will open a new file named `-V`)_.

If your PoC is opening `--` as a file, you can either change rifle.conf to not use `--`, or you could submit a patch to your PoC to support use of the `--` flag. It is highly recommended to submit a patch to your EoC.

**[BEWARE]** Should you choose to edit your rifle.conf, know that you are putting yourself at some level of risk of unforeseen bugs with rifle/ranger!

### Editing rifle.conf
The configuration option you are looking for is in the rifle.conf file in the config directory (default is `~/.config/ranger/rifle.conf`).

The relevant lines in rifle.conf are:  
line 86: `mime ^text, label editor = $EDITOR -- "$@"`  
line 88: `!mime ^text, label editor, ext xml|json|csv|tex|py|pl|rb|js|sh|php = $EDITOR -- "$@"`  
line 207: `label editor, !mime ^text, !ext xml|json|csv|tex|py|pl|rb|js|sh|php = $EDITOR -- "$@"`  
(the lines may vary a bit)

Remove the `--` from those lines, and restart ranger!