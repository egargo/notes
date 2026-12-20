# Linux Notes


## Networking

```bash
# Check specific open port
netstat -tulpn | grep <PORT>

# Kill open port
fuser -k <PORT>
```


## Processes

```sh
# Get PID of a process
pgrep <PROCESS_NAME>

# Kill process gracefully
kill -15 <PID>

# Kill process forcefully
kill -9 <PID>
```


## Systemd

```sh
# Systemd service unit logs
journalctl -u <SERVICE_NAME> -f

# Shut down the system and power off
systemctl poweroff

# Restart the system
systemctl reboot

# Save session to disk and power off
systemctl hibernate
```


## Accounts

```sh
# Create a new user with a home directory and Bash as the default login shell
useradd -m -s /bin/bash <USERNAME>

# Set or change the user's password interactively
passwd <USERNAME>

# Lock the user's account by disabling password authentication
passwd -l <USERNAME>

# Unlock a previously locked user account
passwd -u <USERNAME>

# Delete the user account while keeping their home directory and mail spool
userdel <USERNAME>

# Delete the user account along with their home directory and mail spool
userdel -r <USERNAME>

# Append the user to listed supplementary groups without removing existing group memberships
usermod -aG <GROUP1>,<GROUP2>,<GROUP3> <USERNAME>

# Replace all of the user's supplementary groups with the listed groups
usermod -G <GROUP1>,<GROUP2>,<GROUP3> <USERNAME>

# Create a new group
groupadd <GROUPNAME>

# Delete an existing group
groupdel <GROUPNAME>
```
