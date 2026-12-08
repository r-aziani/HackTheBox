# FACTS

#### Difficulty: Easy | OS: Linux

## Information Gathering

First thing we do when approaching a new machine is a port scanning with `nmap` to see what services are exposed:

![nmap](images/nmap.png)

From this scan we see that we have only SSH and a Web Server; we go check the server on port 80:

![web1](images/web1.png)

## Web Enumeration

We land on this page, and after navigating through it seems like there's nothing interesting, so we try a directory enumeration using `gobuster`:


```bash
azi@azi:~$ gobuster dir -u http://facts.htb -w common.txt 
===============================================================
Gobuster v3.6
by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
===============================================================
[+] Url:                     http://facts.htb
[+] Method:                  GET
[+] Threads:                 10
[+] Wordlist:                common.txt
[+] Negative Status codes:   404
[+] User Agent:              gobuster/3.6
[+] Timeout:                 10s
===============================================================
Starting gobuster in directory enumeration mode
===============================================================
...
/admin                (Status: 302) [Size: 0] [--> http://facts.htb/admin/login]
...
```

From this output we see a redirect to `/admin/login`, se we can go check that page:

![login](images/login.png)

A login page is presented to us; we click on `Create an account` to create a new one and login to the admin page:

![create](images/create.png)

We get a message confirming that our account has been created:

![created](images/created.png)

We now have access to the admin panel:

![panel](images/panel.png)

Looking around it, it looks like there's no much that we can do, and the only interesting thing we get is that `Camaleon v 2.9.0` is running.

## Exploitation

After some research, we get to know that this version is affected by `CVE-2025-2304`, which allows an authenticated privilege escalation.

After getting a Proof of Concept, we can run it to get administrative privileges; since we become an admin, we have right to extract the S3 configuration values:

![dump](images/dump.png)

## Information Gathering

Now that we have access to the S3 buckets, we start an information gathering process:

![buckets](images/buckets.png)

Navigating through the buckets, we see that `internal` has the SSH key, while `randomfacts` is responsible for the web server; we can move the SSH key to web server so we are able to download it:

![key](images/key.png)

We can now download the key by visiting `http://facts.htb/randomfacts/id_ed25519`

## Password Cracking

Now that we have private key, we can try to see to which user it associated to:

![pass](images/pass.png)

We are asked to enter a passphrase, so let's try to crack it:

```bash
# Generating hash
$ ssh2john id_key > hash
# Cracking
$ john hash --wordlist=rockyou.txt 
...
pwd:dragonballz
```

Now that we have the password, we can try to look if there is a user associated to the key:

![user](images/user.png)

We are now able to login with the private key and get access to the machine:

```bash
$ ssh -i id_key trivia@facts.htb
```

## Privilege Escalation

![sudo](images/sudo.png)

We can run `/usr/bin/facter` as root, which allows us to run arbitrary ruby scripts.

Let's create a ruby script in the home directory and then trigger it:

```ruby
exec("/bin/bash")
```

![root](images/root.png)