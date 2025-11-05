# Add user Piazza

Create new username with command (replacing <username> by the new username):

```bash
useradd -m -g users <username>
```

Copy new user's computer public key to the server on the file with path (replacing <username> by the new username):

```bash
vim home/<username>/.ssh/authorized_keys
```

# Disk Space

Since there is not a ton of space in `/home/`. However there is another disk mounted in `/mnt/` with 1.2 Tb. According to Rodrigo Ventura this disk is ephemeral... We think this means that everything gets deleted when the server is rebooted, but nobody actually rebooted it to find out (and please don't do it, Afonso has a big dataset stored in it which would take quite some time to download again...).

TLDR: **Don't store data in /mnt/ that you do not have backed up somewhere else**

## Shared Hugging Face cache

Since there are many people using this server for experiments with LLMs, and the `/mnt/` does not have enough space for these models, there is a shared cache directory on `/mnt/.cache`. To use this cache you should add these lines to you .bashrc:

```bash
export HF_HOME="/mnt/.cache"
export PIP_CACHE_DIR="/mnt/.cache/pip"
```

You also need to be added to the hfcache usergroup, so you have premissions to edit this folder. To do this someone with admin previledges must execute this command:

```bash
sudo usermod -a -G hfcache [username]
```

# Fixing SSH Key Permission Issues

When setting up SSH keys for Git, you might encounter permission errors because you don’t own the `.ssh` folder in your home directory. To fix this, change the ownership of the `.ssh` directory to your user:

```bash
sudo chown -R [username]:[username] ~/.ssh
```

If you get `chown: invalid group: '[username]:[username]'`, it means the group doesn’t exist. Fix it by:

```bash
sudo groupadd [username]
sudo usermod -g [username] [username]
sudo chown -R [username]:[username] ~/.ssh
```
