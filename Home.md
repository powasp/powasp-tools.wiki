# Purdue OWASP Club's `powasp-tools`

`powasp-tools` is a set of BASH scripts that automate or simplify common tasks for Purdue OWASP Club members and ethical hackers.

## To Install

```
$ sudo git clone https://github.com/powasp/powasp-tools/ /powasp
$ sudo bash /powasp/install.sh
$ source ~/.bashrc
```

## To Update
```
$ sudo powasp-update
```

## To Remove
To remove all traces of `powasp-tools` and its associated Docker container, complete the following steps (we hope to have an uninstall script soon):

1. `sudo rm -r /powasp` *CAREFULLY use `sudo rm -rf /powasp` if there are errors!*
2. `sudo rm -r ~/.powasp`
3. Remove the following line from `~/.bashrc`  
   `[[ -f /powasp/.bashrc ]] && source /powasp/.bashrc # Loads POWASP .bashrc`
4. (Optional) Remove the following line from `~/.bash_profile` *Note: this can break other functionalities in your terminal. It is recommended to keep this line unless you know what you're doing!*  
   `[[ -f ~/.bashrc ]] && source ~/.bashrc # Loads .bashrc`
5. To remove the Docker image (~15GB) use `docker rmi powasp/powasp`
6. Restart your computer

***

## Documentation
For extended documentation on each file in `powasp-tools`, check that file's Wiki page!