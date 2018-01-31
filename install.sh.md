# install.sh

This file is run when first installing `powasp-tools`. It ensures that all of the custom commands in this toolkit are available in your shell. It does this by adding the following lines to your bash configuration files:

## Added to `~/.bashrc`
`[[ -f /powasp/.bashrc ]] && source /powasp/.bashrc # Loads POWASP .bashrc`

## Added to `~/.bash_profile`
`[[ -f ~/.bashrc ]] && source ~/.bashrc # Loads .bashrc`

## Explanation
Some systems use `~/.bashrc`, and some use `~/.bash_profile` when loading user configurations for a shell. This can also depend on if you are in a login shell (SSH) or a non-login shell (running a script). For the sake of simplicity, `~/.bash_profile` sources (executes the lines contained in) `~/.bashrc` *(Note: this is very common, and is usually encouraged regardless of which toolkits a person uses)*. `~/.bashrc` then sources `/powasp/.bashrc`. This is so the commands are always available, and always up to date with the latest version of `powasp-tools`.

This way, if more setup commands need to be run at the start of each shell instance, the POWASP club can update the `.bashrc` file contained within `powasp-tools`, and everyone will receive those changes after running `sudo powasp-update` and restarting their shell.