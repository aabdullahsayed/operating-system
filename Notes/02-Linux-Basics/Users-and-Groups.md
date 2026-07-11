# Users and Groups

## What is it?
Linux is multi-user by design. Every process runs as some user; every user can belong to multiple groups, which control shared access to files.

## Why care?
Production servers are shared/secured via users and groups. You'll set up a `deploy` user, add yourself to `docker` group, or debug why a service can't access a file owned by another user.

## Key commands
```bash
whoami                  # current user
id                       # current user, uid, groups
who                       # who's logged in
sudo adduser newuser      # create a user
sudo usermod -aG docker $USER   # add current user to "docker" group
groups                    # list your groups
cat /etc/passwd           # list all users
cat /etc/group             # list all groups
```

## sudo — "superuser do"
Runs a single command with root (admin) privileges.
```bash
sudo apt update        # needs root to modify system packages
```
Be careful — `sudo rm -rf /` is the classic "destroyed my machine" mistake. Always double check paths before using `sudo rm`.

## Switching users
```bash
su - username           # switch user (needs their password)
sudo -i                  # become root
```

## Practical example
You add yourself to the `docker` group so you can run `docker` commands without typing `sudo` every time — but you must **log out and back in** for the group change to apply.
