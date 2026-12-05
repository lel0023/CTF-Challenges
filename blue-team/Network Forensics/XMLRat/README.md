#  XMLRat Lab

**Platform:** CyberDefenders    
**Difficulty:** Easy  
**Duration:** ~30 min   
**Category:** Network Forensics  
**Link:** https://cyberdefenders.org/blueteam-ctf-challenges/xlmrat/

## Scenario
A compromised machine has been flagged due to suspicious network traffic. Your task is to analyze the PCAP file to determine the attack method, identify any malicious payloads, and trace the timeline of events. Focus on how the attacker gained access, what tools or techniques were used, and how the malware operated post-compromise.


## Q1
The attacker successfully executed a command to download the first stage of the malware. What is the URL from which the first malware stage was installed?

Before we start looking into the streams, it is convenient to review the analysis provided by Wireshark in order to find the attacker, or at least establish some initial suspects.

We can view the analysis here:

![q1](./screenshots/q1.png) 

![q1-1](./screenshots/q1-1.png) 

From the image we can easily identify the thread actor, as two of the three IPs are private.  

Knowing that the attacker's IP is "45.126.209.4", we can apply some basic filters:

![q1-2](./screenshots/q1-2.png) 

Investigating the first of the two results by following its HTTP stream, we find something really interesting, an entire function.

![q1-3](./screenshots/q1-3.png) 

The execution of the code results in:

![q1-4](./screenshots/q1-4.png)

And if we deobfuscate it, we have the resulting code:

![q1-5](./screenshots/q1-5.png)

With the code cleaned, we can immediately tell the URL for the download.

## Q2
Which hosting provider owns the associated IP address?

To find this information, we can use any IP geolocation tool. I will be using a website called iplocation.io

![q2](./screenshots/q2.png)

The hosting provider is Reliablesite.net.

## Q3
By analyzing the malicious scripts, two payloads were identified: a loader and a secondary executable. What is the SHA256 of the malware executable?

As previously stated, we found two HTTP streams from the attacker. Analyzing the second stream we can observe a fake image that is hiding a Windows PE file (identifiable by the 4D 5A 90 00 magic bytes header)

![q3](./screenshots/q3.png)

There's also a hidden script below the PE file, which is likely a stealth execution technique. However, we will not inspect it further for now.

![q3-1](./screenshots/q3-1.png)

Now that we have located the executable, we just need to obtain its SHA256 hash.

We can easily do this using CyberChef, as shown in the image.

![q3-2](./screenshots/q3-2.png)

## Q4
What is the malware family label based on Alibaba?

We can obtain this by querying VirusTotal with the obtained SHA256 hash.

![q4](./screenshots/q4.png)

## Q5
What is the timestamp of the malware's creation?

Just like before, we can obtain the malware's creation timestamp using VirusTotal.

![q5](./screenshots/q5.png)

## Q6
Which LOLBin is leveraged for stealthy process execution in this script? Provide the full path.

We already located the stealthy process execution in Q3, we just need to deobfuscate it.

![q6](./screenshots/q6.png)

Now we can see that the path is 
```
"C:\Windows\Microsoft.NET\Framework\v4.0.30319\RegSvcs.exe"
```

## Q7
The script is designed to drop several files. List the names of the files dropped by the script

Looking further into the script, we can find three different files

![q7](./screenshots/q7.png)

The answer is: Conted.vbs, Conted.ps1, Conted.bat