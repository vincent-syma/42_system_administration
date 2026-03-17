# 42_M01: Born2BeRoot

## Table of Contents
- [Project description](#project-description)
- [Project parts - Theory and checks](#project-parts---theory-and-checks)
	- [Virtual Machine](#virtual-machine)
	- [OS: Debian](#os-debian)
	- [APT](#apt)
	- [AppArmor](#apparmor)
	- [Password](#password)
	- [User](#user)
	- [Hostname](#hostname)
	- [LVM & Partitions](#lvm--partitions)
	- [SUDO](#sudo)
	- [UFW](#ufw)
	- [SSH](#ssh)
	- [Bonus: Wordpress + services](#bonus-wordpress--services)

___

## Project description

**Goal of this 42 project:** set up a server using a VirtualBox.

## Project parts - Theory and Checks
### Virtual Machine
- Software simulating physical computer system
- Multiple operating systems simultaneously on the same machine or multiple isolated sessions
- If any issue happens, the VM is **isolated** and is **easy to backup and restore**
- Possibility to run **older OS and apps**
- Good for safe **experimenting and testing** (isolation, safety, different platforms, does not affect the host system)

### OS: Debian
- Beginner-friendly OS
- Good package management
- Many resources and documentation available
- No graphical interface by choice in my project

```bash
echo $DISPLAY				# GUI check: expected nothing

uname --kernel-version		# OS version check
uname -v
```

### APT
- **Advanced Package Tool** - lower-level package manager
- Command-line interface, faster and lightweight
- Default (`sudo apt update`, `sudo apt install`)
```bash
which apt		# check
```

### AppArmor
- **Application Armor**, security module providing Mandatory Access Control (MAC) security
- Restrictions to applications, profiles, paths additional to the file permissions
- Default
```bash
sudo systemctl status apparmor		# check
```


### PASSWORD

#### A STRONG PASSWORD POLICY
- The password expires **every 30 days**.
- The **minimum** number of days allowed before the modification of a password is **2**.
- The user receives a warning message **7 days before** their password **expires**.

```bash
sudo vim /etc/login.defs	# password rules (expiration, change days)
```

- The password must be at least **10 characters** long.
- It must contain an **uppercase** letter, a **lowercase** letter, and a **number**.
- Also, it **must not** contain more than **3 consecutive identical characters**.
- The password **must not** include the **name of the user**.
- **Root password** has to comply with this policy. Only the following rule **does not** apply to the root password:
	- The password must have **at least 7 characters** that are not part of the **former password**.

#### PROS:
- Easy to set and edit (flexible) + immediate effect
- Debian-friendly
- Enforced regular password changes and prevented overly frequent ones
- Passwords too easy to crack by brute force or simple guessing do not pass through the restrictions
- Rules are applied to `root` as well

#### CONS:
- Only local OS passwords
- Restrictions can be annoying to the users and can lead to unmemorable passwords *(risk of forgetting or need to right it down somewhere - not secure)*
- Cannot shield all the types of attacks

```bash
sudo vim /etc/pam.d/common-password		# password quality

# added:
# minlen=10 ucredit=-1 dcredit=-1 lcredit=-1 maxrepeat=3 reject_username difok=7 enforce_for_root
```

### USER

```bash
sudo adduser user_name				# create new user
sudo addgroup group_name			# create a group
sudo adduser user_name group_name	# add user to the group
getent group group_name				# check user being in group
```

### HOSTNAME

```bash
hostname								# hostname check
sudo hostnamectl hostname new_hostname	# modify the hostname
```
### LVM & PARTITIONS

- **Logical Volume Manager** for Linux kernel
- Dynamic resizing of partitions without unmounting
- Easy storage management across multiple physical devices
- Snaphots for backups
- Data between multiple storage devices (performance)
- Physical Volumes, Volume Groups, Logical Volumes (virtual partitions, can span multiple physical ones)
- Encrypted partitions

```bash
lsblk	# partitions check
```

### SUDO

- User with sudo rights can run commands with root rights and does not have to be logged in as root >> root password is protected
- The rights can be specified and restricted for the user.

#### Strict rules:
- Authentication using sudo is limited to **3 attempts** in the event of an incorrect password.
- Each action using sudo is archived, both inputs and outputs in `/var/log/sudo`.
- The TTY mode is enabled.
- The paths that can be used by sudo are restricted:

```bash
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/snap/bin
```

```bash
which sudo									# sudo check

sudo adduser user_name sudo					# assign new user to sudo group
getent group sudo							# check

sudo vim /etc/sudoers.d/sudo_config			# sudo strict rules check

sudo vim /etc/sudoers/						# configuration

su											# log check
cd /var/log/sudo
ls
cat sudo_config

sudo sudoreplay -d /var/log/sudo 00000A		# replay sudo session with code 00000A
```

### UFW
- **Uncomplicated Firewall** for Linux
- Protects ports against unwanted connections from outside
- Setup is easy with commands like `ufw allow` + `ufw deny`
- Writes logs to be auditable

```bash
dpkg -s ufw						# UFW check
sudo service ufw status

sudo ufw status					# check active rules

sudo ufw allow 8181				# add new rule to open port
sudo ufw delete allow 8181		# delete the rule
```

### SSH
- **Secure Shell**, safe remote connection to the server via network
- enables to work on the server even if you are not connected to it physically
- Safety: encryption, logins, logs to be auditable

```bash
which ssh							# SSH check
sudo service ssh status

ssh user_name@localhost -p 4242		# log in user via SSH via key or password
ssh root@localhost -p 4242			# try to connect as root (should not work)
```


### BONUS: Wordpress + services
- A functional WordPress website with these services:
	- lighttpd
	- Mari-aDB
	- PHP
	- Fail2Ban

- http://127.0.0.1:8080 - *works only when VM started*

---

## 👤 Author

**Simona Sucha**
*(also known as ssucha or vincent_syma)* <br>
Python & C · Developer, Software Tester · 42 student

🖥️ GitHub: https://github.com/vincent-syma/ <br>
🔗 LinkedIn: https://www.linkedin.com/in/simona-such%C3%A1-5a1b1928b <br>
✉️ Email: vincent.f.syma@email.cz <br>