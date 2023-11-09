# Lab Computers and Servers

## Overview of lab systems

The VKC Lab has a number of computers and servers
that you may end up using during the course of your lab work.
Talk to Kevin or to your immediate supervisor
if you're unsure about which computer system(s) you'll need to use.

- [`hopper`](#hopper) is a large desktop server
  with 12 CPU cores and 128 Gb of RAM.
  This system is located in the lab in L-wing, but
  primarily used by connecting remotely from your own computer,
  and is reserved for heavy-duty compute tasks.
- [`ada`](#ada) is another large desktop server
  with 8 CPU cores and 64 Gb of RAM.
  This system is located in Vanja and Kevin's office, but
  primarily used by connecting remotely from your own computer,
  and is reserved for medium-heavy compute tasks.
- [`rosalind`](#rosalind) is the large iMac located in the lab.
  This computer may be used for compute that is too much for your own laptop,
  or to use programs with graphical interfaces that we have licenses for
  (eg Geneious, Adobe Illustrator).
- [Raspberry Pis](#raspberry-pis-emmanuelle-and-doudna) are mini-computers
  that can be hooked up to and control physical devices like cameras
  or incubation chambers.


### hopper

- **Primary Administrator**: Kevin
- **URL**: vkclab-hopper.wellesley.edu
- **IP address**: 10.149.0.11

#### Hard-drives

- `/grace`: General purpose, long-term storage
  - 10 Tb HDD
  - WD Elements
  - external drive
  - `/dev/sdc1`
- `/brewster`: High-speed access, databases, scratch space
  - 2 Tb NVMe
  - internal drive
  - `/dev/nvme0n1`
- `/murray`: High-speed access, scratch space
  - 2 Tb SSD
  - external drive
  - `/dev/sdb1`
- `/vassar` : High-speed access, long-term storage
  - 8 Tb SSD
  - internal drive
  - `/dev/sda1`

### ada

- **Primary Administrator**: Kevin
- **URL**: vkclab-hopper.wellesley.edu
- **IP address**: 10.131.0.35

#### Hard-drives

- `/lovelace/`: General purpose
  - 8 Tb HDD
  - G-drive
- `/babbage/`: active computation / scratch
  - 2 Tb SSD
  - WD Passport

### rosalind

- **Primary Administrator**: Shelley
- **URL**: vkclab-rosalind.wellesley.edu
- **IP address**: 10.149.0.36

#### Hard-drives

- `/Volumes/franklin/`: General purpose
  - 8 Tb HDD
  - G-drive
- `/Volumes/elsie`: Backup / General purpose
  - 10 Tb HDD
  - WD Elements
- `/Volumes/ThunderBay`: Backup / Archive
  - 32 Tb RAID
  - OWC

### Raspberry pis (`emmanuelle` and `doudna`)

**Primary Administrator**: Anika

The [RPi Manual](../rpi-manual) contains instructions on how to use an RPi and the Fruit Basket to take photos and videos.

# Setting up SSH access

SSH (**S**ecure **SH**ell) is a protocol for sending
information securely over the internet.
For our purposes, it enables us to send files
and even commands for interacting with software
on remote computers.
This way, you can have a terminal open on your laptop
that has all the power of the lab servers.

This page will help you set up _authentication_
with a lab server.
We don't want just anyone to log in,
so we are using a method of authentication
using "key pair encryption."
Don't worry - you don't need to know what that means
in order to use it effectively.

- If you are a user that needs to set up SSH access for the first time,
  go to the [next section](#users)
- If you are an administrator that needs to set up an account for a new user,
  [go here](/drylab/newusers)
- If you are having problems with either of these things,
  [go here](#troubleshooting)
## Users

If you need to access [lab servers](/drylab/computers) remotely,
you'll need to:

1. Have a user account set up on the server that you need access to.
2. Create an ssh key pair on your local computer (eg your laptop)
3. Have an administrator (eg Kevin) add your public key as an authorized key for your user
4. Set up your computer to use that key when attempting to connect to the lab server

Let's get started!

### 1. User account set up

For this, you'll need a server administrator (eg Kevin or Shelley)
to set up a user account for you on the remote server.

[Open an issue](https://github.com/Klepac-Ceraj-Lab/klepac-ceraj-lab.github.io/issues/new?assignees=kescobo&labels=admin&template=new-user.md&title=%5BNEW+USER%5D+your-name-here)
with the "new user" template.

Add your name to the issue title, eg `[NEW USER] Jane Doe`

Fill out the information requested:

- **Name**: Your name, eg "Jane Doe"
- **Wellesley email**: the user associated with your @wellesley.edu email, eg "jdoe123"
- **Requested username**: Typically your first name, or first initial and last name, all lowercase. Eg "jane"
- **Server(s) you need access to**: Put an `x` between the brackets (and remove the space) for the server(s)
  you need access to. For example, if you need access to `ada` and `rosalind`, it should look like this:

```
- [x] `ada`
- [ ] `hopper`
- [x] `rosalind`
```

- **Public Key** (see below)

### 2. Create SSH key pair

On your local laptop, create a directory in your home folder 
(if it doesn't already exist) called `.ssh/`,
and then change it to be your working directory.

```sh
$ mkdir ~/.ssh/
$ cd ~/.ssh
```

Now, run the `ssh-keygen` command to make a new key pair
for each server you need access to.
If you just run `ssh-keygen` with no arguments,
it will prompt you for a file location and a password.
Or you can enter them as arguments,
the `-f` argument to specify location, and `-N` to specify password.

```sh
$ ssh-keygen -f ada-key -N "Z4utPR9ij#4Go&"
Generating public/private rsa key pair.
Your identification has been saved in foo-key
Your public key has been saved in foo-key.pub
The key fingerprint is:
SHA256:iPHKUK1CnlyabTv9ceVE8H71NStHcNU5BRgIBntDsF4 kevin@gazelle
The key's randomart image is:
+---[RSA 3072]----+
|      oo+....+.oB|
|     . =  .o. oo.|
|  . + + E   o  o+|
| + B * + . o  ..=|
|  O = + S   +..o.|
|   = +     + .o  |
|    = . . . .    |
|     . . o       |
|        .        |
+----[SHA256]-----+
```

If you look in your directory, you should now see 2 files,
one with the file name you specified    
(I recommend `<servername>-key`, eg `ada-key` or `hopper-key`)
and one with the same name and the `.pub` extension.
The first is your *private* key, and the other is your *public* key.

**Do not share your private key**

Add the contents of your public key in the github issue you started above.
You can see the contents of the public key using `cat`:
eg:

```sh
$ cat ada-key.pub
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQDCCS+GHc79dd561BwJ4UHyQqDhNKTy4gvgjQB2WF4v0X4kePuTLbB5yDdbmb2Xo20bqqgjVY8k6Sgx/VT89XiBS3acoPqPYEgakRYysx4T2ARg+rVdnSH7J9YFywbYPvU9k/KTrBCwt1s1q1KM3YfmHpOuFyvydfZoT09J4wd6JXcXe9bfHJmbPK6dpoPCZhC7VgbIzP6ulQTj6d5UUpjwpodwRUXAOPMfb3AzmVXzvcJBtoROMtoCV5977Sh3l6X7gbvg61A8TJrptMV1XJzYmLKk7RMy9Md/KfkB7uNCihq6NVYqR8r47fgws70QxyStCod33JC5RXMq8fSi9fmMxPZqn804vgmKqb+lIWoaiRhYK/qcfkjTFzH/XWHnAGLhy63G6T1eDDp2Vn6zuhhPoViCQaQ0Ep84+pYkixjbDqs6WpMSucY8xrSBTSrZ9E/mKd2hwovjYQPxQg3R6J+Tg6Q+oKhkCGzQSa9YgeqxlHIqMcmEdUZwZclhvikRUhM= kevin@gazelle
```

**WARNING**: If you see a much longer output that begins with `-----BEGIN OPENSSH PRIVATE KEY-----`, *Do Not* share that - it's your private key. Keep it private!

If you need access to multiple servers,
repeat the process above to generate a new key
for each server you need access to.

### 3. Adding your public key as an authorized user

Once you have added the information above to a New User Request issue,
Kevin or Shelley will create a user account on the lab server(s),
and add your public keys to the list of authorized keys.

### 4. Set up your SSH configuration

Now it's time to set up a configuration file
so that when you use `ssh` commands, your system will know what to do.

Create a file in your `~/.ssh` directory
called `config`,
and edit it using a plaintext editor like `notepad`
or visual studio code.

Note: Mac users, if you need to save to a hidden folder like `~/.ssh`,
in Finder (or the save window),
you can press `cmd + shift + .` to reveal them.

The basic setup is:

```
Host <name>
    HostName <url or ip address>
    User <username>
    IdentityFile <path to private key>
```

- `<name>`: This can be whatever you like - this is the name you will use to connect
- `<url or ip address>`: address for the system you're connecting to.
  Info for lab systems [can be found here](/drylab/computers).
- `<username>`: user name from step 1
- `<path to private key>`: eg `~/.ssh/ada-key`

You can have separate entries for each system
that you need to connect to.
For example, this is just part of Kevin's `~/.ssh/config`:

```plaintext
Host ada
    HostName 149.130.201.24
    User kevin
    IdentityFile /home/kevin/.ssh/ada-key
Host hopper
    HostName vkclab-hopper.wellesley.edu
    User kevin
    IdentityFile /home/kevin/.ssh/hopper-key
Host github.com
    User git
    IdentityFile /home/kevin/.ssh/github-key
Host gitlab.com
    User git
    IdentityFile /home/kevin/.ssh/gitlab-key
Host rosalind
    HostName 149.130.162.151
    User kevin
    IdentityFile /home/kevin/.ssh/rosalind-key
```

Once complete, you should be able to do eg `ssh ada`
to connect.

## Troubleshooting

There are a number of problems that can arise when trying to set up SSH access.
The following are issues We've seen before -
if none of them solve your problem,
don't hesitate to contact Kevin to try to resolve it.

### Could not resolve host name

There are a couple of errors that can occur
that report `Could not resolve hostname`.

#### Temporary failure in name resolution

Usually, you'll get this error with typos in your command:

```plaintext
❯ ssh asa
ssh: Could not resolve hostname asa: Temporary failure in name resolution

❯ ssh ada
Welcome to Pop!_OS 21.04 (GNU/Linux 5.11.0-7620-generic x86_64)
```

#### Name or service not known

This typically means you have a typo in the `HostName` field
of your config file.

Occasionally, particularly with `ada` and `hopper`,
it can arise due to network changes at Wellesley
and may require a conversation with LTS.
If you're sure you don't have typos in your config
and this is still happening, let Kevin know.

### Command hangs or "connection timed out"

You must be connected to Wellesley's network,
either through an ethernet cable,
by connecting to the `Wellesley Secure` wifi network,
or connecting to the [Wellesley VPN](https://www.wellesley.edu/lts/techsupport/sslvpn)
in order to connect to a lab server through SSH.

### Too many authentication failures

If there is a problem with your SSH setup,
sometimes you get an error like:

```
Received disconnect from 149.130.201.24 port 22:2: Too many auth
entication failures
Disconnected from 149.130.201.24 port 22
```

Many of these are problems with the remote set up,
which you'll need an admin to solve.

#### Permissions of authorized_keys file

One of the most challenging problems to recognize are problems with permissions.
For security,
SSH requires that the files that enable access to the system are writable only by the user.
This includes the parent `~/.ssh` directory as well.

##### authorized_keys owner

First, check the ownership of the `/home/$USER/.ssh/authorized_keys` file,
where `$USER` is the user that is having trouble connecting.
User `ls -l` to check

```
$ ls -l /home/kevin/.ssh/
total 76
-rw-r--r-- 1 kevin facstaff 1674 Jan 25  2021 aspera.openssh
-rw-rw-r-- 1 root  root     2289 Oct 25 09:41 authorized_keys
-rw-r--r-- 1 kevin facstaff  553 Oct 28  2020 config
-rw------- 1 kevin facstaff 2602 Oct 19  2020 documenter-key
-rw-r--r-- 1 kevin facstaff  570 Oct 19  2020 documenter-key.pub
# ...
```

The 3rd and 4th column here are the user and group respectively.
Here, each of these files are "owned" by the user `kevin` and the group `facstaff`,
except for `authorized_keys`, which is owned by `root` in the group `root`.

If these are not correct (eg if the owner is "root" or something else),
use `chown` command (with `sudo`), eg

```sh
$ sudo chown kevin:facstaff /home/kevin/.ssh/authorized_keys
```

Replace `kevin` with the correct user, and `facstaff` with `students` if appropriate.

##### authorized_keys permissions

The first column in the output of `ls -l` is the permissions.

- The first position is `-` or `d`, which tells you if it's a file or not.
- The next 3 positions are `r`, `w`, and `x`,
  for `r`ead, `w`rite, and e`x`ecute for the **user**.
  If the letter is present, that permission is granted,
  or `-` if it is not.
- The next 3 positions are `r`, `w`, and `x` for the **group**
- The next 3 positions are `r`, `w`, and `x` for **other** (everyone else).

For example,

```
-rw-r--r--
```

Is a file (`-` in the first position),
and the user has read and write permission,
while the group and others have read permission.

Another example:

```
drwxrwxr-x
```

is a directory, where the user and group have read/write/execute
(for directories, "execute" permissions are necessary to open them),
and other have only read and execute.

The only person that can have write access to `authorized_keys`
is the user.
In other words, when you do `ls -l`,
the only `w` can be in the 3rd position.

In this output:

```
$ ls -l /home/kevin/.ssh/
total 76
-rw-r--r-- 1 kevin facstaff 1674 Jan 25  2021 aspera.openssh
-rw-rw-r-- 1 kevin facstaff 2289 Oct 25 09:41 authorized_keys
-rw-r--r-- 1 kevin facstaff  553 Oct 28  2020 config
-rw------- 1 kevin facstaff 2602 Oct 19  2020 documenter-key
-rw-r--r-- 1 kevin facstaff  570 Oct 19  2020 documenter-key.pub
# ...
```

The permissions are `-rw-rw-r--` for `authorized_keys` which shows that both
user AND group have write access.

To fix this, use `chmod` (again, you'll need `sudo`):

```sh
$ sudo chmod g=r /home/kevin/.ssh/authorized_keys
```

**Note**: for SSH, even the parent directory needs to have the correct permissions,
since someone could just move and re-write the directory as an attack.
In other words, the permissions for the `/home/$USER/.ssh` directory
should also be set, usually to `drwx------`.
If not, run

```sh
$ sudo chmod 700 /home/kevin/.ssh
```

where `kevin` is replaced by the appropriate user.

# Setting up `pass` password manager

If you're not using a password manager,
you really should be.
And if you need a password manager for the command line,
[`pass`][^pass] is the way to go.
But it takes some setup.

## Install

The lab servers should already have `pass` installed
and available for all users.
`pass` can be installed with most linux package managers
(eg `sudo apt install pass`) or on a Mac with [`Homebrew`][^brew] (`brew install pass`).

## Set up GPG keys

`Pass` will encrypt your passwords using "GNU privacy guard" (`GPG`).
This is a [key-pair based encryption][^keypair] scheme,
so the first thing you need to do is create your key pairs.
There's a handy guide on [github][^githubgpg], but I'll walk through it here.

From the command line, run `gpg --full-generate-key` and follow the prompts.
You can use the default options for just about everything,

1. Use `RSA` encryption
2. Use 3072 bits (up to 4096 is fine)
3. OK for the key to not expire, but more secure to set expiration (eg 1y)
4. Enter your name and wellesley email address (note is not required)
5. Enter a _strong password that you will remember_
   (this key will give access to all your other passwords, so make sure it's secure and don't share it)

Expanding on point 5 - this is in principle the last password you'll ever need to remember,
It needs to be **really** secure, but also easy to remember.
You can follow [this example](https://preshing.com/20110811/xkcd-password-generator/),
(that site also has a generator, but you can also make your own).

Here's an example of the command line output:

```sh
❯ gpg --full-generate-key
gpg (GnuPG) 2.2.20; Copyright (C) 2020 Free Software Foundation, Inc.
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

gpg: keybox '/home/kevin/.gnupg/pubring.kbx' created
Please select what kind of key you want:
   (1) RSA and RSA (default)
   (2) DSA and Elgamal
   (3) DSA (sign only)
   (4) RSA (sign only)
  (14) Existing key from card
Your selection? 1
RSA keys may be between 1024 and 4096 bits long.
What keysize do you want? (3072)
Requested keysize is 3072 bits
Please specify how long the key should be valid.
         0 = key does not expire
      <n>  = key expires in n days
      <n>w = key expires in n weeks
      <n>m = key expires in n months
      <n>y = key expires in n years
Key is valid for? (0) 0
Key does not expire at all
Is this correct? (y/N) y

GnuPG needs to construct a user ID to identify your key.

Real name: Kevin Bonham
Email address: kbonham@wellesley.edu
Comment: pass key
You selected this USER-ID:
    "Kevin Bonham (pass key) <kbonham@wellesley.edu>"

Change (N)ame, (C)omment, (E)mail or (O)kay/(Q)uit? O
```

## Initialize password store

Now that you have a GPG key pair, you can use it to encrypt your `pass` password store.
First, double check where the GPG keys are, probably in `~/.gnupg/`:

```sh
❯ gpg --list-secret-keys
/home/kevin/.gnupg/pubring.kbx
------------------------------
sec   rsa3072 2021-09-21 [SC]
      66CA3CDE333F5DC2F8D93D375402F446ABFD7FDB
uid           [ultimate] Kevin Bonham (pass key) <kbonham@wellesley.edu>
ssb   rsa3072 2021-09-21 [E]
```

What we need is that long hexedecimal number,
which we'll give to `pass init`:

```sh
❯ pass init 66CA3CDE333F5DC2F8D93D375402F446ABFD7FDB
mkdir: created directory '/home/kevin/.password-store/'
Password store initialized for 66CA3CDE333F5DC2F8D93D375402F446ABFD7FDB
```

That's it! Now you're ready to start storing passwords.

## Using `pass`

There are many examples of usage on the [`pass`][^pass] website,
but the primary uses (for me) are:

1. Storing secure passwords
2. Creating secure passwords
3. Retrieving secure passwords.

### Storing passwords

If you already have passwords that you want to store, it's pretty easy:

```sh
❯ pass insert test
Enter password for test:
Retype password for test:

❯ pass ls
Password Store
└── test
```

Here, `test` is the name of the password.
But we can make them much more informative / organized.
For example, let's say I want to store some passwords for Wellesley,
and some for personal use.

```sh
❯ pass insert wellesley/gmail
mkdir: created directory '/home/kevin/.password-store/wellesley'
Enter password for wellesley/gmail:
Retype password for wellesley/gmail:

❯ pass insert personal/gmail
mkdir: created directory '/home/kevin/.password-store/personal'
Enter password for personal/gmail:
Retype password for personal/gmail:

❯ pass insert personal/facebook
Enter password for personal/facebook:
Retype password for personal/facebook:

❯ pass ls
Password Store
├── personal
│   ├── facebook
│   └── gmail
├── test
└── wellesley
    └── gmail
```

### Generating Passwords

Using short, easy-to remember passwords, or using the same password repeatedly,
is insecure, and happily isn't necessary when you have a password manager.
`pass` will make randomly generated secure passwords for you, then store them.

```sh
❯ pass generate wellesley/other-test 20
The generated password for wellesley/other-test is:
n2~]pirsO+miQH4#Jkn?

❯ pass ls wellesley
wellesley
├── gmail
└── other-test
```

Here, the `20` at the end is the length of the password.
You can use `-n` (or `--no-symbols`) to use only letters and numbers,
and use `-c` to put the password on your clipboard instead of printing it to the screen.

### Retrieving Passwords

To get a password, simply do `pass <name of password>`.
If you forget what you've named a password,
just do `pass ls` (or even just `pass`),
optionally including a subfolder.

```
❯ pass
Password Store
├── personal
│   ├── facebook
│   └── gmail
├── test
└── wellesley
    ├── gmail
    └── other-test

❯ pass personal
personal
├── facebook
└── gmail

❯ pass personal/facebook
youshouldntusefacebook
```

Note, when I entered the last command,
a dialogue popped up that asked me to enter my **GPG key** password.
This won't happen every time,
but about once per hour or so by default (it is possible to change it).

You can also put the password directly onto your clipboard if you use `-c`.

## Conclusions

That's it! You can now use `pass` for all your password needs.
You can also use `git` to keep a version-controlled record of your passwords
and sync them (in encrypted form) to other devices,
use it on your phone etc.

You can also securely store notes and other information,
and pipe passwords to other command line tools.
Enjoy!

## References

[^pass]: https://passwordstore.org
[^brew]: https://brew.sh
[^keypair]: It's not super important to understand this, but GPG is widely used and very secure. You can read more about the methodology here: https://en.wikipedia.org/wiki/Public-key_cryptography
[^githubgpg]: https://docs.github.com/en/github/authenticating-to-github/managing-commit-signature-verification/generating-a-new-gpg-key