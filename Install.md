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

## Other OSes
It should be as simple as `python3 setup.py install`. If not, submit an issue.

## What next?
See [setup](https://github.com/hrfee/jellyfin-accounts/wiki/Setup).