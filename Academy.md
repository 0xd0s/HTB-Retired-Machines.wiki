This machine was a part of TCM Practical Ethical Hacking capstone.

# Enumeration

## NMAP
As always I started with an nmap scan. The results show that FTP, SSH and HTTP are running. 
```
$ sudo nmap -sV -sC -O -oN nmapReults 172.16.16.136
Starting Nmap 7.92 ( https://nmap.org ) at 2022-09-04 18:19 EDT
Nmap scan report for 172.16.16.136
Host is up (0.00075s latency).
Not shown: 997 closed tcp ports (reset)
PORT   STATE SERVICE VERSION
21/tcp open  ftp     vsftpd 3.0.3
| ftp-anon: Anonymous FTP login allowed (FTP code 230)
|_-rw-r--r--    1 1000     1000          776 May 30  2021 note.txt
| ftp-syst: 
|   STAT: 
| FTP server status:
|      Connected to ::ffff:172.16.16.132
|      Logged in as ftp
|      TYPE: ASCII
|      No session bandwidth limit
|      Session timeout in seconds is 300
|      Control connection is plain text
|      Data connections will be plain text
|      At session startup, client count was 4
|      vsFTPd 3.0.3 - secure, fast, stable
|_End of status
22/tcp open  ssh     OpenSSH 7.9p1 Debian 10+deb10u2 (protocol 2.0)
| ssh-hostkey: 
|   2048 c7:44:58:86:90:fd:e4:de:5b:0d:bf:07:8d:05:5d:d7 (RSA)
|   256 78:ec:47:0f:0f:53:aa:a6:05:48:84:80:94:76:a6:23 (ECDSA)
|_  256 99:9c:39:11:dd:35:53:a0:29:11:20:c7:f8:bf:71:a4 (ED25519)
80/tcp open  http    Apache httpd 2.4.38 ((Debian))
|_http-title: Apache2 Debian Default Page: It works
|_http-server-header: Apache/2.4.38 (Debian)
MAC Address: 00:0C:29:5F:C5:27 (VMware)
Device type: general purpose
Running: Linux 4.X|5.X
OS CPE: cpe:/o:linux:linux_kernel:4 cpe:/o:linux:linux_kernel:5
OS details: Linux 4.15 - 5.6
Network Distance: 1 hop
Service Info: OSs: Unix, Linux; CPE: cpe:/o:linux:linux_kernel

OS and Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 22.20 seconds

```

There are several items that indicate the host if running Linux but one of the first things I noticed was that FTP may allow for Anonymous logins and there is a note.txt file that I may be able to pull down. 

## FTP
Just to verify the version number that NMAP reported I wanted to perform a banner grab. As you can see in the screen shot below that version is vsFTPd 3.0.3.

![ftp_banner](https://user-images.githubusercontent.com/101422939/188514550-2925dd7d-e1c9-46ab-9a3f-07489567b57b.png)

Now I wanted to check the Anonymous login and grab the note.txt file.
![ftp_login](https://user-images.githubusercontent.com/101422939/188514737-b85be132-1366-4ca8-8e4a-1c0f369c7d24.png)

The note.txt file provides some good information. For starters it provides the structure of the students table. It also includes a username and password that I can maybe use later. The last thing it tells us is that password reuse is in play (which I was going to try anyway).

![notes](https://user-images.githubusercontent.com/101422939/188514647-8c2b2579-ea5c-405b-8881-b7b7fafd4ada.png)

## HTTP
I started my HTTP enumeration by visiting the website just to see what information it may provide. The base URL is a default Apache2 webpage. 

![default webpage](https://user-images.githubusercontent.com/101422939/188514949-78dc7e4e-887b-473e-92c4-814cc63b4ce6.png)

Next, I start directory enumeration with dirb and ffuf. In the below screen shots you can see that the main findings are the webpages phpmyadmin and academy. 

![drib](https://user-images.githubusercontent.com/101422939/188515006-d1c767d5-4784-4afb-bb2f-a1b67baab610.png)
![ffuf](https://user-images.githubusercontent.com/101422939/188515071-2692d284-849c-4cb5-b1a2-80ae783a755a.png)

Now I have somewhere to insert the credentials I found in the note.txt file. I tried to insert the credentials (10201321:cd73502828457d15655bbd7a63fb0bc8) as is but it dawned on me that the password is likely hashed or encoded. Hash-identifier helped me determine it was hashed using md5.
 
![hash-identifier](https://user-images.githubusercontent.com/101422939/188515176-126f5ee8-8714-4ba6-99da-81964876e2fe.png)

Next I used hashcat to crack the password. 

![hashcat](https://user-images.githubusercontent.com/101422939/188515233-fe04a75f-68bc-4524-a1a0-85a9d9ffe6ce.png)

So, the credentials are 10201321:student. These credentials don't work on the myphpadmin page but they do get me into the academy page. 

![academyLogin](https://user-images.githubusercontent.com/101422939/188515372-ae6ff177-92bb-4335-98ec-17ae2e01f29c.png)

## Foot hold
Poking around on the academy page I found a file upload option under 'My Profile'. The first thing I did was check to see if the site checked for file type when uploading. I created a test php file that prints Hello World. I was able to upload it without issue and when I navigated to the file path it printed Hello World as seen below.

![helloworld_php](https://user-images.githubusercontent.com/101422939/188515548-f7191aeb-b487-428e-9829-67d047b6c707.png)

This is our way in!! I used the reverse shell from https://github.com/pentestmonkey/php-reverse-shell/blob/master/php-reverse-shell.php. This requires that I change lines 49 and 50 to include my IP address and port. I uploaded this file, navigated to the file in the browser and I have shell.

![php-rev-shell-webpage](https://user-images.githubusercontent.com/101422939/188515665-c4a742e5-8c75-4e19-9ebb-422b92d9dfef.png)

![shell](https://user-images.githubusercontent.com/101422939/188515654-73deae54-6656-46d0-b806-64a4e794ef31.png)

## Persistence
On initial access I am user www-data. This means I am likely to be able to view the www directory. Deep into the www directory there is a config.php file that contains some credentials. 

![grimmieCreds](https://user-images.githubusercontent.com/101422939/188515720-399a114c-4ee0-4693-8c68-0f8c08c27ea4.png)

So, these credentials are for a mysql database but from looking into the /etc/passwd file we know that grimmie is also a user on the system. With this information I thought I would try to use the credentials to ssh into the machine and it worked. 

![ssh_w_grimmie](https://user-images.githubusercontent.com/101422939/188515764-44a9c7ce-2444-429b-831e-73cdd798d118.png)

## Privilege Escalation

At this point I got stuck and had to rely on TCM for assistance. There is a backup.sh file that lives in /home/grimmie/. I was unable to find out how exactly this file gets executed as it didn't show up in any cronjobs. However, we can modify this file to include a reverse bash shell. On execution the reverse shell gives us root. 

![rev_shell_bash](https://user-images.githubusercontent.com/101422939/188515792-f197c370-70e2-46e2-b3c1-7e9507f9bf23.png)

![root](https://user-images.githubusercontent.com/101422939/188515810-617d727a-997f-4e6d-94f9-15524d98e212.png)
