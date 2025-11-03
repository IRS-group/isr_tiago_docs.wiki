# Add user Piazza

Create new username with command (replacing <username> by the new username):

`useradd -m -g users <username>`

Copy new user's computer public key to the server on the file with path (replacing <username> by the new username):

`vim home/<username>/.ssh/authorized_keys`

# Disk Space

Since there is not a ton of space in `/home/`. However there is another disk mounted in `/mnt/` with 1.2 Tb. According to Rodrigo Ventura this disk is ephemeral... We think this means that everything gets deleted when the server is rebooted, but nobody actually rebooted it to find out (and please don't do it, Afonso has a big dataset stored in it which would take quite some time to download again...).

TLDR: **Don't store data in /mnt/ that you do not have backed up somewhere else**

## Shared Hugging Face cache

Since there are many people using this server for experiments with LLMs, and the `/mnt/` does not have enough space for these models, there is a shared cache directory on `/mnt/.cache`. To use this cache you should add these lines to you .bashrc:

```
export HF_HOME="/mnt/.cache"
export PIP_CACHE_DIR="/mnt/.cache/pip"
```

You also need to be added to the hfcache usergroup, so you have premissions to edit this folder. To do this someone with admin previledges must execute this command:

```
sudo usermod -a -G hfcache [username]
```