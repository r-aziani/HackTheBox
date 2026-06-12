# WingData 

#### Difficulty: Easy | OS: Linux

## Information Gathering

First thing we do when approaching a new machine is a port scanning with `nmap` to see what services are exposed:

![nmap](images/nmap.png)

From this scan we see that we have only SSH and a Web Server; we go check the server on port 80:

![web1](images/web1.png)

Looking on this page the only interesting we find is an error when we click on the 'Client Portal' button in the top right corner:

![web1](images/web2.png)

This message tells us that there probably is the virtual host 'ftp.wingdata.htb'. Let's add it to our `/etc/hosts` file and let's go check for it on the browser:

![ftp](images/ftp.png)

From the page we land on we can see that Wing FTP Server v7.4.3 is running; we can check if any known 
CVE affecting this service exists.

This version is affected by CVE-2025-47812, which allows us RCE without authentication.

## Exploitation

Now that we have found a CVE allowing us to execute arbitrary commands, we can prepare to get a reverse shell; we create a bash script and offer it via web:

![rev](images/rev.png)

Let's open a listener and trigger the script on the target machine:

![rev2](images/rev2.png)

![user](images/user.png)

## Post Exploitation - Information Gathering

After getting a shell, we try to get user flag in wacky's home directory, but we don't have the permission to do so; for this reason we can begin a new information gathering process to look for credentials or vulnerabilities.

![notuser](images/notuser.png)

We start looking for info in the current pwd; after some time looking around, we finally get into this interesting file:

```bash
$ pwd
/opt/wftpserver/Data/1/users
$ cat wacky.xml
...
<Password>32940defd3c3ef70a2dd44a5301ff984c4742f0baae76ff5b8783994f8a503ca</Password>
...
```

We try to crack this hash using a wordlist, but we get no success; going back to information gathering we found the salt of hash:

```bash
$ pwd
/opt/wftpserver/Data/1
$ cat settings.xml
...
<EnablePasswordSalting>1</EnablePasswordSalting>
<SaltingString>WingFTP</SaltingString>
...
```

Now that we have the hash and the salt, we can crack it: 

```bash
azi@azi:~$ echo '32940defd3c3ef70a2dd44a5301ff984c4742f0baae76ff5b8783994f8a503ca:WingFTP' > hashWacky.txt
azi@azi:~$ hashcat -m 1410 hashWacky.txt rockyou.txt
...
wacky:!#7Blushing^*Bride5

```

Now that we have the password, we can finally ssh as `wacky@wingdata.htb` and get the user flag.

## Post Exploitation - Privilege Escalation

![sudo](images/wacky.png)

We see that we can run a python script as sudo; after some research, we find that it is vulnerable to CVE-2025-4517, a path traversal which allows us to write in an arbitrary directory: we can use it to write in `root/.ssh`.

After finding a Proof of Concept and transfering it to the victim machine, we can run it to overwrite the ssh key:

```bash
# Script that creates a malicious TAR archive
$ python3 CVE-2025-4517.py
Created backup_1000.tar
# Executing vulnerable script to overwrite SSH keys
$ sudo python3 /opt/backup_clients/restore_backup_clients.py --backup backup_1000.tar --restore restore_dir
```

Now that we overwritten root's SSH keys, we can log in and get root access to the machine:

```bash
$ ssh -i root_key root@wingdata.htb
```