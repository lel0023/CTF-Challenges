# Ulysses Lab

**Platform:** CyberDefenders    
**Difficulty:** Medium  
**Duration:** ~90 min  
**Category:** Endpoint Forensics  
**Link:** https://cyberdefenders.org/blueteam-ctf-challenges/ulysses/
 
## Scenario
A research server was flagged for suspicious activity after multiple failed authentication attempts. Analysts detected a brute-force attack, unauthorized outbound connections, and possible persistence mechanisms. Using Volatility,
a custom Debian5_26 profile was loaded to analyze memory dumps and identify malicious processes. Your task is to investigate forensic artifacts, determine the attacker's entry point, and uncover any deployed payloads.

The image verifies the Volatility profile integration and displays the initial process list from the compromised system.

![q0](./screenshots/q0.png) 

## Tools

- Volatility 3  
- Exterro FTK Imager

## Q1
The attacker was performing a Brute Force attack. What account triggered the alert?

For this lab, we are given 3 files.
 
![q1](./screenshots/q1.png) 

The file **"victoria.kcore"** represents the virtual memory space of a Linux Kernel. It is essentially a RAM dump of a running Linux machine.

The file **"victoria.memdump"** is a raw memory dump.

The file **"victoria.sda1"** contains a disk partition  (specifically the first partition of the sda drive, which on Linux systems typically holds the root '/' file system or the boot files).

The file **Debian5_26** contains the required libs for volatility3 to work with the partition. We have to unzip it in the following folder volatility3\symbols\linux.

To begin with, we should analyze the ".sda1" file, as it contains the file system, which should be enough to determine the account that triggered the alert.

Looking at the /var/log/auth.log file, which contains every login attempt, we find out that the user we were searching for is "ulysses".

![q1-1](./screenshots/q1-1.png) 

## Q2
During investigating the logs. How many failed login attempts were alerted by the same user?

After extracting the auth.log file using FTK, we can use the command Select-String.

```
 (Select-String -Path ".\auth log.txt" -Pattern "Failed .*ulysses").Count
```

We can count how many lines contains the pattern "Failed + ulysses".

The result is 32.

## Q3
What kind of system runs on the targeted server?

We can find the system running in the target in the file /etc/issue


![q3](./screenshots/q3.png) 

Debian GNU/Linux 5.0 

## Q4
What is the victim's IP address?

We can find the network interface IP in /var/lib/dhcp3. Where every IP given by the dhcp is registered.

![q4](./screenshots/q4.png) 

As we can see, there's only one IP given by the dhcp, so we know that the IP of the victim is 192.168.56.102.


## Q5
What are the attacker's two IP addresses?

We already know the first one as it was used in the brute force attack, "192.168.56.1"