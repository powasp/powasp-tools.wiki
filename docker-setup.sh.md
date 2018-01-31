# docker-setup.sh

This file pulls the `powasp/powasp` docker image and configures persistent storage on the user's computer. It also pulls `powasp/powasp-tools` from GitHub and places it in a persistent location. The docker can be accessed using `pwn`.

## Persistent Storage

Persistent storage is needed so files that are changed in a docker container can be stored and accessed in later docker containers (each time a docker image is run, any uncommitted changes from the previous session are lost). The storage directories are created on the user's local machine at the following locations:

`~/.powasp/powasp` *Contains the `powasp-tools` that will be used within the docker container*  
`~/.powasp/persistent` *Contains the user's files that they wish to be persistent*

**IMPORTANT:** Any files that should be kept at the end of a docker session (logs, etc) should be stored in `~/.powasp/persistent`. *Do not edit the files in `~/.powasp/powasp` directly.*

### Storage Mapping
Directories on the local machine are mapped to the docker machine and can be found at the following locations:

```
LOCALMACHINE          DOCKER
------------          ------------
~/.powasp/powasp      /powasp
~/.powasp/persistent  /persistent
```