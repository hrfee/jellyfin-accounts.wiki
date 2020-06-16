## Docker 
Available on [docker hub](https://hub.docker.com/r/hrfee/jellyfin-accounts).
```
hrfee@lab:~/jellyfin-accounts# sudo docker create \
                               --name "jf-accounts" \ # Whatever you want to name it
                               -p 8056:8056 \
                               -v /path/to/.jf-accounts:/data \ # Equivalent of ~/.jf-accounts
                               -v /path/to/jellyfin:/jf \ # Path to jellyfin config directory
                               -v /etc/localtime:/etc/localtime:ro \ # Makes sure time is correct
                               hrfee/jellyfin-accounts
```
To build from Dockerfile instead,

```
hrfee@lab:~$ mkdir jellyfin-accounts
hrfee@lab:~$ cd jellyfin-accounts
hrfee@lab:~/jellyfin-accounts# wget https://raw.githubusercontent.com/hrfee/jellyfin-accounts/master/Dockerfile
hrfee@lab:~/jellyfin-accounts# sudo docker build -t jellyfin-accounts .
```
**Note**: Sometimes watchdog (used for watching Jellyfin directory) will not work on the directory mounted to `/jf`. This is probably a permissions issue, but a quick (albeit possibly dangerous) fix is to to create the container with `--privileged` as an option.

**Windows note**: This will not work on Docker for windows, although someone with a similar watchdog related problem said [this](http://blog.subjectify.us/miscellaneous/2017/04/24/docker-for-windows-watch-bindings.html) workaround worked for them.
## Pip
`hrfee@lab:~$ pip install jellyfin-accounts`

* Note: if you get a dependency error on linux, try installing `libssl-dev` or the equivalent on your system.

## Manual build/install
First, make sure you have poetry installed. See [here](https://python-poetry.org/docs/) for instructions.

Then clone the repo.

`hrfee@lab:~$ git clone https://github.com/hrfee/jellyfin-accounts.git`

Then enter the directory, grab python dependencies and run the install.

```
hrfee@lab:~$ cd jellyfin-accounts
hrfee@lab:~/jellyfin-accounts# poetry update
hrfee@lab:~$ poetry install
```

From there, you can run `poetry run jf-accounts` every time, or you can build a package with `poetry build`. The resulting wheel can be found in `dist/`, where you can run `pip install <filename>.whl` to install.

## Windows
There used to be an issue with dependencies, but i've since discovered that it was completely unnecessary anyway. Installation should be the same as above through pip.

## What next?
See [setup](https://github.com/hrfee/jellyfin-accounts/wiki/Setup).