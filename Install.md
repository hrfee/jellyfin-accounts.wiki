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
## Debian
First, ensure all the necessary dependencies are installed.

`hrfee@lab:~$ sudo apt-get install libsasl2-dev python3-dev python3-pip libldap2-dev libssl-dev`

Next, acquire the software.

`hrfee@lab:~$ git clone https://github.com/hrfee/jellyfin-accounts.git`

Then enter the directory, grab python dependencies and run the install.

```
hrfee@lab:~$ cd jellyfin-accounts
hrfee@lab:~/jellyfin-accounts# pip3 install -r requirements.txt
hrfee@lab:~$ python3 setup.py install
```
## Windows

From my comment [here](https://www.reddit.com/r/jellyfin/comments/fz6r70/i_made_an_invite_system_for_jellyfin/fnv9u69?utm_source=share&utm_medium=web2x), regarding the same issue debian has with `lber.h` if you don't install the dependencies:

> This is a dependency issue, I believe installing [python-ldap](https://www.lfd.uci.edu/~gohlke/pythonlibs) first from here should work. If not, there’s always the option of running in WSL or docker.

I haven't actually tested this, but if anyone has, hmu.

## Other OSes
It should be as simple as `python3 setup.py install`. If not, submit an issue.

## What next?
See [setup](https://github.com/hrfee/jellyfin-accounts/wiki/Setup).