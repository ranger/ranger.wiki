Creating `r.shell` script somewhere in your PATH (like at `/usr/local/bin`) will allow you to expand your shell aliases inside `:shell ...` command. It's certainly useful, when you have several hundreds of them.

Script `r.shell`:

    #!/bin/bash

    # EXPL: simplify when r.shell -c $SHELL
    if [[ $# == 2 && $1 == -c && ($2 == $SHELL || $2 == '$SHELL') ]]
    then shift 2; fi

    # EXPL: overwrite when SHELL=r.shell
    [[ -x /usr/bin/zsh ]] \
    && export SHELL=/usr/bin/zsh \
    || export SHELL=/usr/bin/bash

    # USE: Interactive shell
    (($#)) || exec ${SHELL:?}

    # USE: Cmdline populated with aliases
    [[ $1 != -c ]] || shift
    exec ${SHELL:?} -c '
    (( $(id -u) )) || HOME=/home/${SUDO_USER:-${USER:-${USERNAME:?}}}
    source ~/.shell/aliases
    [[ ${SHELL:?} =~ zsh$ ]] && setopt aliases || shopt -s expand_aliases
    eval "$@"
    ' "$0" "$@"

Of course, you need to change the way to launch ranger, as I don't recommend exporting SHELL globally:

    alias r.ranger='SHELL=/usr/local/bin/r.shell ranger'
    $ r.ranger

Another way of doing this is spawning a shell and sourcing the aliases file. Here is an example in `rc.conf`:

    map A shell bash -c $'shopt -s expand_aliases; source ~/.profile\n my_alias'