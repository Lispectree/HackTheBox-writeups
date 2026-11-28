Hack The Box — Tenet

Hello there! Today, I'll be sharing my walkthrough of Tenet, a Linux machine on Hack The Box rated **Medium** difficulty.

This was an interesting box that tested my understanding of web application vulnerabilities, PHP object deserialization, credential reuse, and Linux privilege escalation through a race condition.

Let's get into it!
 Enumeration
 Network Scanning

After starting the target machine, I performed network reconnaissance using Nmap to identify exposed ports and running services.

![Nmap Scan](images/tenet_nmap_scan.png)

The scan identified two open ports:

    Port 22 (SSH): Secure Shell service.

    Port 80 (HTTP): Web server.

Since an HTTP service was exposed, I prioritised investigating the web application to identify potential entry points.


 Web Application Enumeration

I navigated to the target IP address through a browser to examine the website hosted on the machine.

![Web Homepage](images/tenet_web_homepage.png)

After confirming that the web server was accessible, I proceeded with directory enumeration to identify additional resources and potentially interesting files.


Using a common TXT-file wordlist, I discovered a WordPress directory, indicating that the target was hosting a WordPress installation.

![Directory Enumeration](images/tenet_dir_enumeration.png)

I added the discovered hostname to my local /etc/hosts file, mapping it to the target IP address. This allowed me to access the WordPress application using its hostname.


 WordPress Enumeration and Information Discovery

After accessing the WordPress website, I examined its publicly accessible content, including the comments section.


![WordPress Comment Discovery](images/tenet_comment_found.png)

During this process, I discovered an interesting comment referencing a particular PHP file and suggesting the existence of a backup copy.


This provided an initial lead for further investigation.


I attempted to access the referenced PHP file directly, but it did not reveal useful information. However, investigating its backup counterpart resulted in the file being downloaded to my local machine.


I subsequently examined the downloaded PHP source code to understand its implementation and identify potential security vulnerabilities.


 Initial Access
 Identifying PHP Object Deserialization

Analysis of the downloaded PHP backup file revealed functionality that could be exploited through PHP object deserialization.


PHP serialization converts an object or data structure into a string representation that can be stored or transmitted. Deserialization reconstructs the original object or data structure from that representation.


The security risk arises when an application deserializes untrusted, user-controlled data without appropriate validation.


In PHP, object deserialization can trigger special methods known as magic methods. These methods are automatically invoked during particular object lifecycle events.


One particularly relevant magic method is __destruct(), which is executed when an object is destroyed or when script execution terminates.


In the vulnerable application, the __destruct() method performed a file-writing operation using file_put_contents().


Because the object's properties influenced the file-writing operation, an attacker could manipulate the serialized object's properties to control the destination filename and the data written to it.


This created an opportunity to achieve arbitrary file creation within the web application's accessible directory.
 Exploiting the Deserialization Vulnerability

I leveraged the identified vulnerability by crafting a serialized PHP object with modified property values.


The objective was to manipulate the object's file-writing functionality to create a PHP file containing executable code.


By supplying the crafted serialized object through the application's vulnerable input, I triggered the object's destructor and caused the application to write the PHP payload to the target filesystem.


This resulted in the creation of a web shell.

![Successful Web Shell](images/tenet_successful_webshell.png)

 Obtaining a Web Shell and Reverse Shell

After successfully creating the PHP web shell, I accessed it through the browser to execute commands on the target system.


Although this provided command execution, interacting through a web shell was less convenient than using an interactive terminal.


I therefore established a reverse shell connection to my attacking machine.


The connection was successful, providing command-line access to the target under the www-data account, which is used by the web server.


 Post-Exploitation
 WordPress Configuration File Analysis

With an established shell as www-data, I began examining the WordPress installation and its configuration files.


I located wp-config.php, which contained the database connection configuration, including the MySQL username and password.


![User Credentials](images/tenet_user_cred.png)
Although these credentials were intended for database authentication, I considered the possibility that the same credentials had been reused for another service.


I tested the credentials against SSH authentication and discovered that they were valid.


This demonstrated a password reuse weakness.
 SSH Authentication as the Local User

Using the recovered credentials, I successfully authenticated to the target through SSH as the corresponding local user.


This provided a more stable shell and access to a user account with additional system privileges compared to the initial www-data account.
![SSH Login](images/tenet_ssh-login.png)


 Privilege Escalation
 Sudo Permission Enumeration

After obtaining access as the local user, I enumerated the commands available for execution with elevated privileges using:

sudo -l

The output revealed that the user was permitted to execute a particular script with root privileges.
![Path to Root](images/tenet_path_to_root.png)

I examined the script to understand its functionality, identify how it handled files, and determine whether its execution could be manipulated.


 Identifying the Race Condition

![Race Condition Exploitation Loop](images/tenet_loop_racecond.png)

Analysis of the script revealed that it handled SSH public keys through a temporary file before transferring the resulting file to root's authorized_keys.


The process introduced a timing vulnerability because the temporary file was created before the intended contents were fully written and transferred.


This created a window of opportunity in which another process could potentially modify the temporary file before the privileged operation completed.


A race condition occurs when the outcome of an operation depends on the timing or ordering of concurrent events.


In this case, the objective was to exploit the interval between temporary-file creation and the completion of the privileged file-writing operation.
 Developing a Repeatable Exploitation Loop

Rather than relying on a single exploitation attempt, I developed a loop to repeatedly attempt exploitation of the temporary-file creation process.


The objective was to place my own SSH public key into the temporary file before the privileged script completed its operation.


If successful, the resulting file transferred to root's authorized_keys would contain my public key alongside the key the script originally intended to install.


This would allow me to authenticate as root using the corresponding private key.


The repeated execution increased the likelihood of successfully exploiting the short timing window.


 Obtaining Root Access

After successfully exploiting the race condition, my SSH public key was added to root's authorized_keys.


I then authenticated to the target through SSH using the corresponding private key.

![Root Access](images/tenet_root.png)

The authentication was successful, granting me root-level access to the machine and completing the privilege escalation process.


 Conclusion and Lessons Learned

The Tenet machine demonstrated several important security concepts involving web application vulnerabilities and Linux privilege escalation.


The initial compromise involved identifying an insecure PHP deserialization implementation that could be manipulated to trigger unintended file-writing operations.


Post-exploitation enumeration revealed credentials stored within the WordPress configuration file, which were subsequently reused to obtain SSH access as a local user.


Finally, the privilege escalation process demonstrated how unsafe temporary-file handling and race conditions can undermine the security of privileged scripts.
Key Technical Takeaways

    PHP Object Deserialization: Understanding the security implications of deserializing untrusted data and how magic methods can introduce exploitable behaviour.

    Web Application Exploitation: Identifying insecure object handling and leveraging it to achieve arbitrary file creation and remote command execution.

    Credential Enumeration: Examining application configuration files for exposed credentials and identifying password reuse across services.

    Race Conditions: Understanding timing-dependent vulnerabilities and the security risks associated with temporary-file handling.

    Linux Privilege Escalation: Identifying weaknesses in privileged scripts and exploiting them to obtain unauthorised root access.


