# Linux Basic Commands – Complete Notes

---

## Day 6 Whiteboard Reference

Whiteboard Link:  
https://www.icloud.com/freeform-copy/2D879B89-619F-4913-B5D2-F267407C49FB#Linux_commands

---

# Introduction to Linux Commands

Linux is an operating system widely used in:

- Servers and cloud environments  
- DevOps and automation workflows  
- Software development  
- AI/ML infrastructure  
- Networking and cybersecurity  

Most Linux interactions happen through the **terminal (command line interface).**

Commands allow:

- File management  
- System administration  
- Process monitoring  
- Software installation  
- Automation scripting  

---

# Basic Navigation Commands

## pwd (Print Working Directory)

### Definition

Displays the current directory path where you are working.

### Example

pwd

Output:

/home/pranav/projects

---

## ls (List Directory Contents)

### Definition

Lists files and directories in the current location.

### Examples

Basic listing:

ls

Detailed listing:

ls -l

Show hidden files:

ls -a

Human-readable sizes:

ls -lh

---

## cd (Change Directory)

### Definition

Used to move between directories.

### Examples

Move to a directory:

cd Documents

Move back one directory:

cd ..

Go to home directory:

cd ~

Go to root directory:

cd /

---

# File and Directory Management

## mkdir (Make Directory)

Creates a new directory.

Example:

mkdir project

Create nested directories:

mkdir -p project/src/components

---

## rmdir (Remove Empty Directory)

Deletes an empty directory.

Example:

rmdir project

---

## rm (Remove Files/Directories)

Deletes files or directories.

Delete file:

rm file.txt

Delete directory recursively:

rm -r folder

Force delete:

rm -rf folder

Important:

Use with caution because deletion is permanent.

---

## touch (Create Empty File)

Creates a new empty file.

Example:

touch file.txt

Used for:

- Creating files quickly  
- Updating timestamps  

---

## cp (Copy Files)

Copies files or directories.

Copy file:

cp file.txt backup.txt

Copy directory:

cp -r folder backup_folder

---

## mv (Move or Rename)

Moves or renames files.

Rename file:

mv old.txt new.txt

Move file:

mv file.txt /home/user/Documents/

---

# Viewing File Content

## cat (Concatenate)

Displays file content.

Example:

cat file.txt

Also used to combine files.

---

## less (View Large Files)

Scrollable file viewer.

Example:

less logfile.log

Controls:

- Up/down arrow → scroll  
- q → quit  

---

## head (First Lines)

Shows first lines of file.

Example:

head file.txt

First 20 lines:

head -n 20 file.txt

---

## tail (Last Lines)

Shows last lines of file.

Example:

tail file.txt

Live log monitoring:

tail -f logfile.log

---

# File Permissions

## chmod (Change Permissions)

Changes file permissions.

Example:

chmod 755 script.sh

Permission breakdown:

- 7 = read, write, execute  
- 5 = read, execute  

Symbolic example:

chmod +x script.sh

---

## chown (Change Ownership)

Changes file owner.

Example:

sudo chown user file.txt

Change owner and group:

sudo chown user:group file.txt

---

# System Information Commands

## whoami

Shows current logged-in user.

Example:

whoami

Output:

pranav

---

## uname

System information.

Example:

uname -a

Shows:

- Kernel version  
- OS details  

---

## df (Disk Usage)

Displays disk space usage.

Example:

df -h

Human-readable output.

---

## free (Memory Usage)

Displays RAM usage.

Example:

free -h

---

# Process Management

## ps

Shows running processes.

Example:

ps aux

---

## top

Real-time system monitoring.

Example:

top

Shows:

- CPU usage  
- Memory usage  
- Running processes  

Exit with:

q

---

## kill

Terminates process.

Example:

kill 1234

Force kill:

kill -9 1234

(1234 = process ID)

---

# Networking Commands

## ping

Checks connectivity.

Example:

ping google.com

Used for:

- Network testing  
- Latency checking  

---

## ifconfig / ip addr

Shows network interface details.

Example:

ifconfig

or modern command:

ip addr

---

## curl

Transfers data from URLs.

Example:

curl https://example.com

Common uses:

- API testing  
- Downloading files  
- Automation scripts  

---

# Package Management (Ubuntu/Debian)

## apt update

Updates package list.

Example:

sudo apt update

---

## apt upgrade

Upgrades installed packages.

Example:

sudo apt upgrade

---

## apt install

Install software.

Example:

sudo apt install git

---

# Searching and Finding

## find

Search for files.

Example:

find . -name file.txt

Search entire system:

sudo find / -name config.yaml

---

## grep

Search inside files.

Example:

grep "error" logfile.log

Case insensitive:

grep -i "error" logfile.log

Recursive search:

grep -r "error" .

---

# Command History

## history

Shows previously executed commands.

Example:

history

Re-run command:

!10

(Executes command number 10.)

---

# Useful Shortcuts

## Clear terminal

clear

or

Ctrl + L

---

## Stop running command

Ctrl + C

---

## Background process

command &

Example:

python script.py &

---

# Real-World Linux Usage Example

Typical developer workflow:

1. Navigate project:

cd project

2. Create environment:

python3 -m venv venv

3. Install dependencies:

pip install -r requirements.txt

4. Monitor logs:

tail -f app.log

5. Deploy services:

sudo systemctl restart nginx

---

# Best Practices

- Avoid running commands as root unnecessarily  
- Double-check rm -rf commands  
- Keep system updated  
- Use permissions carefully  
- Monitor system resources regularly  

---

# Interview Quick Answers

## What is Linux?

An open-source operating system widely used for servers, development, and cloud computing.

## What is terminal?

A command-line interface used to interact with the Linux operating system.

## Difference between rm and rmdir?

rm deletes files/directories, while rmdir removes only empty directories.

---

# Summary

Linux commands help manage:

- Files and directories  
- Processes and memory  
- Networking  
- System administration  
- Automation workflows  

Mastering Linux commands is essential for:

- DevOps engineers  
- Developers  
- AI engineers  
- System administrators  

---
