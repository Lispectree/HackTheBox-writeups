# Bastard – Hack The Box

**Platform:** Hack The Box  
**Difficulty:** Medium  
**Operating System:** Windows  
**Focus:** Web Application Exploitation and Windows Privilege Escalation

## Introduction

Bastard is a retired Windows machine on Hack The Box, rated Medium difficulty. The objective of this assessment was to identify and exploit vulnerabilities in a web application to gain initial access, followed by privilege escalation to obtain SYSTEM-level privileges on the underlying Windows machine.

The assessment involved web reconnaissance, Drupal enumeration, vulnerability research, web shell deployment, reverse shell establishment and Windows privilege escalation.

This write-up documents the thought process behind each stage, including the tools used, the findings obtained and the decisions that guided the investigation.

## Reconnaissance

As with any penetration test, the first step was reconnaissance. Before interacting with the target application, we needed to understand what services were running and identify potential entry points.

We started by performing an Nmap scan against the target machine to discover open ports and the services associated with them.

The scan revealed three open ports:

- 80 – HTTP
- 135 – MSRPC
- 49154 – Windows RPC service

Since port 80 was hosting a web application, we decided to focus our initial investigation on the HTTP service.

**Nmap Scan**

![Nmap Scan](images/Bastard_nmap_scan.png)

## Web Enumeration

Having identified HTTP as one of the available services, our next step was to investigate the web application.

Before opening the website in a browser, we used WhatWeb to fingerprint the web server and identify the technologies running behind it.

The results revealed that the website was running Drupal, an open-source Content Management System (CMS).

A CMS is a software platform that allows users to create, manage and publish website content without having to build every component from scratch. Drupal is one example.

Identifying the CMS was important because these platforms can introduce additional attack surfaces through their modules, extensions, administrative interfaces and potentially vulnerable versions.

We also used Wfuzz during web enumeration to investigate the target's web content and identify potentially interesting paths. Although the output revealed several findings, Drupal was particularly interesting because it gave us a specific technology to investigate further.

**WhatWeb Fingerprinting**

![Web Enumeration](images/Bastard_web_enum.png)

## Web Application Investigation

After identifying Drupal, we accessed the website through a browser to investigate its functionality and look for potential weaknesses.

The homepage presented us with a login form containing username and password fields. We also noticed an account creation feature.

Rather than immediately attempting to exploit anything, we decided to investigate how the application handled account registration.

### Username Enumeration

We attempted to register a username that was likely to exist already, such as `admin`.

The application responded with a notification indicating that the username was already in use.

This was interesting because the application was revealing whether a particular username existed. Such behaviour can provide an attacker with a way to identify valid usernames, making it a potential username enumeration attack surface.

We noted this observation for further investigation.

**Username Enumeration**

![Possible Username Enumeration](images/Bastard_possibleuserenum.png)

### Investigating robots.txt

Next, we decided to investigate the website's `robots.txt` file.

For context, `robots.txt` is a file used to provide instructions to web crawlers, such as Googlebot, about which parts of a website they should or should not crawl.

One section worth paying attention to is the `Disallow` directive. It lists paths that crawlers are instructed not to access.

Although these paths are not necessarily sensitive, they can reveal interesting locations on the web server that may otherwise go unnoticed during reconnaissance.

We examined the paths listed in the file and began investigating them individually.

**robots.txt**


![Robots.txt Enumeration](images/Bastard_webenum_robots.png)

### Drupal Version Disclosure

During this investigation, we discovered an interesting file named `CHANGELOG.txt`.

Upon accessing it, we were able to identify the specific Drupal version running on the target: Drupal 7.54.

This was a significant finding. Up until this point, we only knew that the application was running Drupal. However, identifying the exact version allowed us to narrow down our research and investigate publicly documented vulnerabilities affecting that particular release.

With this information, we now had a more specific direction for our next stage: identifying a potential vulnerability that could provide initial access to the machine.

**Drupal CHANGELOG.txt**

![Drupal Version Identification](images/Bastard_version_iden.png)

# Vulnerability Research

Having identified Drupal 7.54, we moved on to researching potential vulnerabilities affecting the CMS.

We used SearchSploit to search for publicly documented exploits associated with Drupal.

During this search, we identified a Drupal 7.x Services Module Remote Code Execution exploit listed on Exploit-DB as **41564**.

We downloaded the exploit script and opened it to examine its contents and understand how it interacted with the target application.

Before executing it, we needed to modify its configuration to match our target environment.

In particular, we adjusted the target URL and the Drupal Services endpoint so that the exploit would communicate with the correct application.

This step was important because exploit scripts often contain configuration values that must be adapted to the environment being tested.



## Initial Access – PHP Web Shell

After modifying the exploit to match our target environment, we executed the script.

The exploit successfully created a PHP web shell named `tobi.php` on the target.

A web shell is a script placed on a web server that allows an attacker to execute commands remotely through HTTP requests, provided the server executes the script with sufficient permissions.

The PHP code used in our web shell was:

```php
<?php system($_REQUEST["cmd"]); ?>
```

The `system()` function allows PHP to execute an operating-system command, while `$_REQUEST["cmd"]` retrieves the command supplied through the request.

With the web shell created, our next step was to verify whether we could execute commands on the target.

**PHP Web Shell – tobi.php**


### Verifying Command Execution

We accessed the newly created web shell using `curl` and supplied a command through the `cmd` parameter.

We used:

```bash
curl "http://TARGET-IP/tobi.php?cmd=whoami"
```

The response returned:

```text
nt authority\iusr
```

This confirmed that we had achieved remote command execution through the web shell.

The command was running under the `NT AUTHORITY\IUSR` account, a low-privilege account associated with IIS web server operations.

Although this gave us an initial foothold, the web shell was not particularly convenient for interactive exploration.

**Web Shell Verification**

![Web Shell](images/Bastard_web_shell.png)

##  Reverse Shell Establishment

Having confirmed command execution, we decided to establish a reverse shell.

A web shell allows us to execute commands through HTTP requests, but repeatedly sending requests is less convenient than having an interactive command-line session.

A reverse shell provides a more practical way to interact with the compromised machine. In this setup, the target initiates a connection back to our attacking machine.

We generated a Windows reverse-shell executable using MSFvenom.

Next, we started a Python HTTP server on our Kali machine to host the executable. This allowed the Windows target to retrieve the file.

Since Netcat was available on our attacking machine but not on the Windows target, we used Windows `certutil` to transfer the executable.

After transferring the file, we started a Netcat listener on our Kali machine and executed the reverse-shell executable on the target.

The target connected back to our listener, giving us an interactive shell.


![Low-Privilege Access](images/Bastard_low_priv.png)

## User-Level Access

With the reverse shell established, we began exploring the compromised Windows machine to understand the environment and identify accessible files.

During this process, we investigated the `Dimitris` user directory and examined the files available to us.

We also located the `user.txt` flag.

On Hack The Box machines, flags are often placed in predictable user directories, such as the Desktop. However, it is important to enumerate the actual filesystem rather than assume the flag's location.

After navigating to the appropriate directory, we read the `user.txt` file and successfully retrieved the user flag.


![User Flag](images/Bastard_user_txt.png)



## Windows Privilege Escalation Enumeration

Having obtained user-level access, our next objective was to investigate whether the current privileges could be escalated.

We began by gathering information about the Windows operating system using the `systeminfo` command.

```cmd
systeminfo
```

The output identified the target as running **Windows Server 2008 R2 Datacenter**, with OS version/build `6.1.7600`.

System information is particularly useful during Windows privilege escalation because it provides details about the operating system, architecture, installed updates and other characteristics that can help identify potential vulnerabilities.



### Windows Exploit Suggester

After collecting the system information, we saved the output to a file and attempted to use Windows Exploit Suggester to identify potential vulnerabilities affecting the target.

The tool compared the system information against its vulnerability database and suggested several possible exploits.

However, we encountered compatibility issues while trying to run the older Windows Exploit Suggester script. We also explored alternative approaches, including WES-NG, before continuing our investigation.

This was a useful reminder that security tools do not always work smoothly in every environment. Understanding their requirements and troubleshooting compatibility issues are part of the penetration-testing process.



## Privilege Escalation – MS15-051

During further investigation of the potential vulnerabilities, we researched the vulnerability identifiers returned by our enumeration process.

This led us to **MS15-051**, associated with **CVE-2015-1701**, a Windows local privilege-escalation vulnerability.

We researched the vulnerability and located exploit code hosted on GitHub.

After obtaining the exploit, we downloaded it to our Kali machine and prepared to transfer it to the compromised Windows system.

We started a Python HTTP server on Kali and used Windows `certutil` to download the exploit onto the target.

Once the file had been transferred, we executed it with the appropriate callback IP address and port.

We also started a Netcat listener on our attacking machine to receive the incoming connection.

The exploit successfully established an elevated shell, allowing us to move beyond the privileges of the initial compromised account.



## Proof of Compromise

After receiving the elevated shell, we needed to verify that privilege escalation had succeeded.

We executed:

```cmd
whoami
```

The output was:

```text
nt authority\system
```

This confirmed that we had successfully escalated privileges to `NT AUTHORITY\SYSTEM`, the highest privilege level on the compromised Windows machine.


![Root Access](images/Bastard_root_access.png)

After confirming SYSTEM-level access, we located and retrieved the `root.txt` flag.

The flag contents have deliberately been omitted from this write-up to avoid disclosing the answer to other people attempting the machine.

## Lessons Learned

Working through Bastard provided several important lessons about web application security and Windows privilege escalation.

** Reconnaissance is more than identifying open ports.**

Identifying the services running on a target is only the beginning. Investigating the technologies behind those services can reveal additional attack surfaces and guide further enumeration.

** Information disclosure can make exploitation easier.**

The exposed Drupal version in `CHANGELOG.txt` helped narrow down vulnerability research. Similarly, username enumeration can provide attackers with useful information about valid accounts.

** Public exploit databases are valuable research resources.**

SearchSploit and Exploit-DB helped us connect the identified Drupal version to a known vulnerability. However, finding an exploit is only one part of the process; understanding its requirements and adapting it to the target environment are equally important.

** Understanding web shells and reverse shells is important.**

The web shell provided an initial way to execute commands remotely, while the reverse shell offered a more interactive method of working with the compromised machine.

** Windows enumeration is essential for privilege escalation.**

Information such as the operating system version, build and patch level can help identify potential privilege-escalation vulnerabilities.


** Initial access does not mean the assessment is complete.**

Obtaining a low-privilege shell is only one stage of an assessment. Further enumeration may reveal weaknesses that allow an attacker to obtain more extensive access.

##  Remediation Recommendations

The compromise of Bastard demonstrated how weaknesses in a web application and an unpatched Windows operating system can combine to provide an attacker with extensive access.

The following recommendations address the weaknesses and attack paths identified during the assessment.

###  Upgrade the Drupal Installation

**Finding:** The target was running Drupal 7.54, an outdated release.

**Risk:** Older CMS versions may contain publicly documented vulnerabilities that attackers can exploit to execute commands or compromise the application.

**Remediation:**

- Migrate to a currently supported Drupal release.
- Apply security updates promptly.
- Maintain an inventory of installed modules and extensions.
- Remove unsupported or unnecessary components.

###  Restrict Access to Information-Disclosure Files

**Finding:** The publicly accessible `CHANGELOG.txt` file disclosed the Drupal version.

**Risk:** Version disclosure can help attackers identify relevant vulnerabilities and select suitable exploits.

**Remediation:**

- Remove unnecessary publicly accessible diagnostic and version-disclosure files.
- Restrict access to files that are not required for normal application operation.
- Review the web root for other unnecessary information-disclosure resources.

###  Prevent Username Enumeration

**Finding:** The registration functionality disclosed when a username was already in use.

**Risk:** Attackers may use this behaviour to identify valid usernames and support targeted authentication attacks.

**Remediation:**

- Use generic responses for account registration and authentication.
- Avoid revealing whether a particular username or email address exists.
- Implement appropriate rate limiting and monitoring for repeated registration attempts.

### Secure Drupal Services Functionality

**Finding:** The vulnerable Drupal Services functionality provided an avenue for remote code execution.

**Risk:** Successful exploitation may allow an attacker to execute commands on the web server.

**Remediation:**

- Upgrade Drupal and vulnerable modules.
- Disable unnecessary Services functionality and endpoints.
- Restrict access to exposed API endpoints.
- Review module configurations and permissions regularly.

### Apply the Principle of Least Privilege

**Finding:** Initial command execution occurred under the `NT AUTHORITY\IUSR` account.

**Risk:** A compromised web-server account may allow an attacker to access files and resources available to that account.

**Remediation:**

- Run web applications with the minimum permissions required.
- Restrict filesystem access for web-server accounts.
- Separate application permissions from administrative privileges.
- Prevent web-server accounts from accessing sensitive directories and credentials unnecessarily.

### Restrict Unauthorised File Transfers and Execution

**Finding:** The attack chain involved transferring and executing an executable on the Windows target.

**Risk:** Unrestricted file transfers and executable execution can make it easier for attackers to deploy malicious tools after obtaining initial access.

**Remediation:**

- Apply application control policies where appropriate.
- Restrict write and execute permissions on sensitive directories.
- Monitor suspicious use of utilities such as `certutil`.
- Implement endpoint detection and monitoring to identify unusual process execution and file transfers.

### Patch the Windows Operating System

**Finding:** The target was running Windows Server 2008 R2 Datacenter and was vulnerable to the MS15-051 privilege-escalation attack path demonstrated in the lab.

**Risk:** Unpatched operating systems may expose known vulnerabilities that allow attackers with existing access to escalate their privileges.

**Remediation:**

- Apply the relevant Microsoft security updates.
- Maintain a regular patch-management process.
- Upgrade unsupported operating systems to currently supported versions.
- Regularly assess systems for missing security updates.

### Monitor Privilege-Escalation Activity

**Finding:** The exploitation process ultimately resulted in SYSTEM-level access.

**Risk:** An attacker with SYSTEM privileges can gain extensive control over the operating system and its resources.

**Remediation:**

- Monitor suspicious process creation and privilege changes.
- Review Windows security logs regularly.
- Deploy appropriate endpoint protection and detection capabilities.
- Investigate unusual execution of binaries from temporary or writable directories.

## Conclusion

Bastard provided a practical demonstration of how weaknesses in a web application can serve as an entry point into an underlying Windows system.

The assessment began with network reconnaissance and web enumeration, which led to the identification of an outdated Drupal installation. Further investigation revealed the Drupal version, allowing us to research and exploit a vulnerable Services module to obtain initial access.

We then established a reverse shell, explored the compromised system and retrieved the user flag. Subsequent Windows enumeration and vulnerability research led us to the MS15-051 privilege-escalation vulnerability, which allowed us to obtain SYSTEM-level access.

Beyond the exploitation process, this machine reinforced the importance of proper reconnaissance, vulnerability research, troubleshooting, operating-system enumeration and security remediation.

It also demonstrated why penetration testing should go beyond identifying vulnerabilities: understanding their impact and providing practical recommendations for fixing them is an equally important part of securing an environment.
