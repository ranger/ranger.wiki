Here is a place for useful custom commands. Share what you got!

### Quick editing rc.conf

```:map X chain shell vim -p ~/.config/ranger/rc.conf %rangerdir/config/rc.conf; source ~/.config/ranger/rc.conf```

Explanation: By starting the binding with a "chain" command, we can supply multiple commands separated by ";".  The first command opens vim with the custom rc.conf and the default rc.conf as a reference in two separate tabs.  When you close vim, the second command will source the default config, so that your changes take effect in the current ranger instance.