# Linux Environment Verification -- Command Observations

## 1. `id`

**Observation:**\
I used the `id` command to check my user account details. It showed my
username, user ID (UID), group ID (GID), and the groups I belong to.
This confirms my account information and the permissions assigned to my
user.

------------------------------------------------------------------------

## 2. `echo $SHELL`

**Observation:**\
I used the `echo $SHELL` command to find out which shell my system is
using. The output showed the default shell for my account. The shell is
responsible for accepting and executing the commands I type in the
terminal.

------------------------------------------------------------------------

## 3. `pwd`

**Observation:**\
The `pwd` command displayed my current working directory. This tells me
exactly where I am in the Linux file system. It helps me know where my
files and folders are being created or accessed.

------------------------------------------------------------------------

## 4. `ls -la`

**Observation:**\
I used the `ls -la` command to view all the files and directories in my
current workspace. It also showed hidden files along with details like
permissions, owner, size, and modification date. This gives a complete
view of the contents of the directory.

------------------------------------------------------------------------

## 5. `ping -c 4 google.com`

**Observation:**\
I used the `ping` command to verify my network connectivity. The command
successfully sent and received packets from Google's server, which
confirmed that my internet connection was working properly. It also
displayed the packet transmission statistics.
