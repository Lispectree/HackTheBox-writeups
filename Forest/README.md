## Introduction

Forest is an easy-rated Windows machine on Hack The Box that focuses heavily on Active Directory enumeration and privilege escalation.

The machine demonstrates how seemingly separate security weaknesses can be combined to compromise an entire Windows domain.
 The assessment begins with identifying exposed services and discovering valid domain usernames. From there, an account with Kerberos pre-authentication disabled provides an opportunity for AS-REP roasting, allowing us to recover credentials and obtain our initial access.

After gaining access as `svc-alfresco`, the next challenge is understanding the account's permissions within Active Directory. Using BloodHound, we discover a chain of excessive permissions involving Account Operators and Exchange Windows Permissions. We exploit these relationships to create a new domain account, grant it DCSync privileges and retrieve the Administrator NTLM hash.

Finally, we use Pass-the-Hash to authenticate as Administrator and obtain the root flag.

This walkthrough explains the commands, the concepts behind them and the security implications of the weaknesses discovered.

---

# Initial Reconnaissance

The first stage of the assessment was reconnaissance. Before attempting to access the machine, I needed to understand which services were exposed and identify potential entry points.

I used Nmap to scan the target.

The scan revealed several open ports associated with Windows and Active Directory services.
![Initial Nmap Scan](images/forest_nmap_scan.png)

One particularly interesting discovery was TCP port 445, which is commonly used by SMB. Other services associated with Active Directory, including LDAP and Kerberos, were also relevant to the assessment.

 Why this matters

Port discovery helps us decide which services deserve further investigation.

For example:

- SMB can expose shared resources and information about domain users.
- LDAP can provide information about Active Directory objects.
- Kerberos is central to Windows domain authentication.
- WinRM can provide remote administrative access when valid credentials and appropriate permissions are available.

Rather than immediately attempting to exploit a service, the objective at this stage was to build an understanding of the target's exposed attack surface.

# SMB Enumeration and Username Discovery

After identifying SMB on port 445, I investigated the service to determine whether it exposed useful information.

SMB, or Server Message Block, is a network protocol used for sharing files, printers and other resources.

Although SMB is commonly associated with Windows, it is not exclusive to Windows. Linux systems can also support SMB through implementations such as Samba.

In Active Directory environments, SMB and related RPC services can sometimes expose information about domain users, groups and shared resources.

I used `enum4linux` to automate several SMB and RPC enumeration techniques.

The information retrieved during enumeration helped identify valid domain usernames.
![SMB Enumeration](images/forest_smb_enum.png)

 Why usernames are useful

A username by itself does not give us access to an account. However, it provides an identity that we can investigate further.

For example, once we have a list of usernames, we can test whether any accounts have Kerberos configurations that expose them to attacks such as AS-REP roasting.

This is why username enumeration is an important part of an Active Directory assessment.

The discovered usernames were saved in a file for use during the next stage.

#  AS-REP Roasting

With a list of domain usernames available, I moved on to checking whether any accounts were vulnerable to AS-REP roasting.

To understand the attack, we first need to understand Kerberos pre-authentication.

## Understanding Kerberos pre-authentication

Kerberos is an authentication protocol widely used in Windows Active Directory environments.

When a user attempts to authenticate, the Domain Controller normally requires the user to complete a preliminary verification process known as pre-authentication.

This provides an additional layer of protection because the user must demonstrate knowledge of their password before receiving the requested authentication response.

However, Active Directory allows administrators to disable Kerberos pre-authentication for individual accounts.

This configuration can introduce a security weakness.

## How AS-REP roasting works

When pre-authentication is disabled for an account, an unauthenticated party can request an authentication response for that account without first proving knowledge of its password.

The Domain Controller returns an AS-REP response containing encrypted information protected using a key derived from the account's password.

An attacker can extract the relevant encrypted material and attempt to crack it offline.

The important distinction is that the attacker does not immediately receive the plaintext password. Instead, they obtain encrypted material that can be used to test password guesses without repeatedly interacting with the Domain Controller.

## Retrieving the AS-REP hash

I used Impacket's `GetNPUsers.py` to check the usernames discovered during enumeration.

```bash
impacket-GetNPUsers htb.local/ -usersfile users.txt -dc-ip <DC_IP> -format hashcat
```
![AS-REP Hash Retrieved](images/forest_user_hash.png)

Breaking down the command:

- `htb.local/` identifies the target domain.
- `-usersfile users.txt` supplies the list of usernames to test.
- `-dc-ip` specifies the Domain Controller's IP address.
- `-format hashcat` requests output in a format suitable for Hashcat.

The tool checks the supplied accounts and identifies those for which Kerberos pre-authentication is disabled.

During this process, I discovered that `svc-alfresco` was vulnerable and successfully obtained an AS-REP hash.

## Cracking the hash

Obtaining the hash was only part of the process. The next step was recovering the password associated with it.

I used Hashcat to attempt offline password cracking.

```bash
hashcat -m 18200 <HASH_FILE> <WORDLIST>
```

The `-m 18200` option specifies the Hashcat mode for Kerberos 5 AS-REP etype 23 hashes.

Hashcat compares password candidates from the supplied wordlist against the encrypted material.

The password for `svc-alfresco` was successfully recovered.
![Cracked Password](images/forest_cracked_passw.png)

 Why this was important

We had moved from simply identifying a potentially vulnerable account to obtaining valid credentials.

Those credentials gave us an opportunity to authenticate to the target and establish our initial foothold.

# Initial Access — Evil-WinRM

With the recovered `svc-alfresco` credentials, I attempted to establish a remote session using Evil-WinRM.

Evil-WinRM is a tool that provides remote PowerShell access to Windows systems through Windows Remote Management.

It allows an authenticated user to interact with the target remotely, provided that the account is authorised to use WinRM.

I used the following command:

```bash
evil-winrm -i <TARGET_IP> -u svc-alfresco -p '<PASSWORD>'
```

The command specifies the target IP address, username and recovered password.

Authentication was successful, and I obtained a remote PowerShell session as `svc-alfresco`.

Although this provided access to the machine, the account was not a Domain Administrator.
![Initial Access as svc-alfresco](images/forest_low_priv.png)

The next step was therefore to investigate the account's privileges and determine whether its existing permissions could be used to move towards a more privileged identity.

I also located and retrieved the user flag at this stage.
![User Flag](images/forest_user.txt.png)

# Active Directory Enumeration with BloodHound

After obtaining initial access, I needed to understand how `svc-alfresco` was connected to other users, groups and permissions within the domain.

This is where BloodHound became particularly useful.

BloodHound is an Active Directory analysis tool that collects and visualises relationships between domain objects.

It helps security testers identify relationships that may create privilege-escalation opportunities.

For example, a low-privileged user might belong to a group that has control over another group. That second group might have permissions over the domain itself.

Individually, these relationships may not appear especially important. When connected, however, they can reveal a path to much higher privileges.

## Collecting Active Directory information

I used `bloodhound-ce-python` to collect information from the domain.

```bash
bloodhound-ce-python -d htb.local -u svc-alfresco -p '<PASSWORD>' -ns <DC_IP> -dc FOREST.htb.local -c All --zip
```

The command uses the compromised account to authenticate to Active Directory and collect information.

Some of the important options include:

- `-d`: Specifies the domain.
- `-u`: Specifies the username.
- `-p`: Supplies the account password.
- `-ns`: Specifies the DNS server to use.
- `-dc`: Identifies the Domain Controller.
- `-c All`: Requests all supported collection categories.
- `--zip`: Packages the collected data into a ZIP archive.

The resulting ZIP file was imported into BloodHound CE for analysis.
![BloodHound Enumeration](images/forest_bloodhound_enum.png)

## Analysing the BloodHound results

Once the data had been imported, I examined the domain graph to understand the relationships between the compromised account and other Active Directory objects.

The analysis revealed that `svc-alfresco` was connected through nested group membership to Account Operators.

More importantly, Account Operators had a `GenericAll` relationship over the Exchange Windows Permissions group.

BloodHound also revealed that Exchange Windows Permissions had `WriteDACL` over the domain object.

This combination was the foundation of the privilege-escalation path.

# Understanding the Active Directory Permissions

Before exploiting the discovered relationships, it is important to understand why these permissions were significant.

## GenericAll

`GenericAll` is a powerful Active Directory permission that provides extensive control over a target object.

In this case, Account Operators had GenericAll over the Exchange Windows Permissions group.

This meant that an account with the relevant inherited permissions could modify the group, including changing its membership.

This was useful because it provided a way to introduce an account we controlled into the Exchange Windows Permissions group.

## WriteDACL

Every Active Directory object has an access control list that determines which users and groups can perform particular actions on that object.

The DACL, or Discretionary Access Control List, contains the permissions that control access to the object.
![User Group Memberships](images/forest_user_groups.png)

`WriteDACL` allows a principal to modify the permissions recorded in that DACL.

In this case, Exchange Windows Permissions had WriteDACL over the domain object.

This meant that a principal with that permission could modify the domain's access control entries and potentially grant another account additional rights.

 Why the combination mattered

The attack path depended on two important relationships:

1. Account Operators had GenericAll over Exchange Windows Permissions.
2. Exchange Windows Permissions had WriteDACL over the domain object.

By controlling the group membership and then using the domain-level permission, it became possible to grant a separate account the replication rights needed for DCSync.

This demonstrates why Active Directory permissions must be evaluated as connected relationships rather than isolated entries.

# Investigating Group Memberships

Before proceeding, I examined the group memberships associated with `svc-alfresco`.

The objective was to understand how the compromised account was connected to Account Operators.

This is important because Active Directory supports nested group memberships.

A user does not always need to be directly added to a privileged group to inherit permissions associated with that group. Membership can be inherited through relationships between groups.

This is one reason why simply checking a user's direct group memberships may not reveal the full extent of their effective privileges.

BloodHound helped make these relationships visible and identify the relevant path.

# Creating a New Domain User

After identifying the relationship between Account Operators and Exchange Windows Permissions, I created a separate domain user that I could control.

The new account was named `Lispectree`.

The purpose of creating a separate account was to use it during the next stage of the privilege-escalation process.

I then added the new account to the Exchange Windows Permissions group.
![Creating New Domain User](images/forest_useradd.png)

This gave the account access to the permissions associated with that group, including the important WriteDACL relationship over the domain object.

However, being a member of Exchange Windows Permissions did not automatically make the new account a Domain Administrator.

The next step was to use the domain-level permission to assign the replication rights required for DCSync.

#  Understanding DCSync

DCSync is an Active Directory attack technique that abuses the directory replication functionality normally used by Domain Controllers.

## Understanding directory replication

In an Active Directory environment, Domain Controllers replicate directory information between one another.

This allows multiple Domain Controllers to maintain consistent information about the domain, including user accounts, groups and other directory objects.

Replication is a legitimate and necessary part of Active Directory operation.

However, the replication process is protected by specific permissions.

An account with the appropriate replication rights can request directory data from a Domain Controller.

If those permissions are obtained by an attacker, they can abuse the replication mechanism to retrieve sensitive information, including password hashes.

This is what makes DCSync particularly dangerous.

The attacker does not necessarily need direct access to the Domain Controller's filesystem. They can request replication data remotely by using the relevant directory replication functionality.

## Important DCSync permissions

The permissions commonly associated with DCSync include:

- `DS-Replication-Get-Changes`
- `DS-Replication-Get-Changes-All`
- `DS-Replication-Get-Changes-In-Filtered-Set`

The first two are particularly important for obtaining the directory replication data required for a typical DCSync attack.

Our objective was to grant the new `Lispectree` account the required replication permissions over the domain.
![Assigning DCSync Rights](images/forest_new_user_rights_dc.png)

## Assigning DCSync Permissions with PowerView

To modify the domain object's permissions, I used PowerView.

PowerView is a PowerShell tool from the PowerSploit framework. It provides functionality for querying and interacting with Active Directory objects and permissions.

After transferring PowerView to the target and loading it into the remote PowerShell session, I used the `Add-DomainObjectAcl` function.

The command was:

```powershell
Add-DomainObjectAcl -Credential $Cred -TargetIdentity "DC=htb,DC=local" -PrincipalIdentity "Lispectree" -Rights DCSync
```

Breaking down the command:

- `Add-DomainObjectAcl` modifies the access control list of an Active Directory object.
- `-Credential $Cred` supplies the credentials used for the operation.
- `-TargetIdentity` identifies the domain object whose permissions are being modified.
- `-PrincipalIdentity` identifies the account receiving the permissions.
- `-Rights DCSync` specifies the replication rights to assign.

The target identity `DC=htb,DC=local` represents the domain root object.

The command was used to grant `Lispectree` the replication permissions required for DCSync.

## Verifying the permissions

After assigning the permissions, I needed to verify that the operation had worked.

This is an important part of a penetration test. Running a command is not sufficient evidence that the intended security change occurred.

I checked the permissions associated with the new account and confirmed that it had:

- `DS-Replication-Get-Changes`
- `DS-Replication-Get-Changes-All`

![Verifying DCSync Permissions](images/forest_newuser_dcsync_ass.png)

With these permissions confirmed, the account was ready to perform the DCSync operation.

# Performing the DCSync Attack

With the required replication permissions assigned, I returned to my Kali machine to perform the DCSync attack.

I used Impacket's `secretsdump.py`.

```bash
impacket-secretsdump htb.local/Lispectree:'<PASSWORD>'@<DC_IP>
```

The tool authenticated using the new domain account and requested directory replication data from the Domain Controller.

Because the account now had the necessary replication permissions, the operation was successful.

The output included password hashes belonging to domain accounts, including the NTLM hash associated with the Administrator account.
![Successful DCSync](images/forest_successful_dcsync.png)

Why this was a major escalation

At this stage, the attack had progressed significantly.

We began with a service account whose password was recovered through AS-REP roasting.

We then used Active Directory group relationships and excessive permissions to create another account with DCSync rights.

The result was access to sensitive credential material from the domain, including the Administrator NTLM hash.

The next step was to use that hash to authenticate as Administrator.

# Pass-the-Hash

After obtaining the Administrator NTLM hash, I used a technique known as Pass-the-Hash.

Normally, authentication involves supplying a password.

However, certain Windows authentication mechanisms allow an attacker to authenticate using an NTLM hash without knowing the original plaintext password.

This is the principle behind Pass-the-Hash.

I used Impacket's `psexec.py` to attempt authentication with the recovered Administrator hash.

```bash
impacket-psexec -hashes <LM_HASH>:<NTLM_HASH> htb.local/Administrator@<DC_IP>
```

The `-hashes` option accepts the LM hash followed by the NTLM hash.

Using the recovered Administrator credential material, I successfully authenticated and obtained a privileged shell on the target.
![Administrator Pass-the-Hash](images/forest_pass_the_hash.png)

This confirmed that the attack chain had successfully progressed from the initial `svc-alfresco` account to Administrator-level access.

# Retrieving the Root Flag

With Administrator access established, I navigated to the Administrator user's directory and retrieved the root flag.

![Root Flag](images/forest_root.txt.png)

At this point, the machine was fully compromised.

The assessment had demonstrated how a combination of Kerberos misconfiguration, excessive group permissions and improperly controlled directory replication rights could result in full domain compromise.

---

#  Remediation and Security Recommendations

Forest demonstrates how several Active Directory weaknesses can combine to create a serious security incident.

The compromise did not depend on one isolated vulnerability. Instead, the attack chain involved a vulnerable service account, excessive group permissions, an overly permissive domain ACL and the ability to obtain sensitive directory replication data.

The following recommendations would help prevent similar attacks in a real environment.

## Enforce Kerberos Pre-Authentication

The initial foothold was obtained because the `svc-alfresco` account had Kerberos pre-authentication disabled.

Organisations should ensure that Kerberos pre-authentication is enabled for domain accounts unless there is a documented and justified operational requirement for disabling it.

Administrators should regularly audit accounts with the `DONT_REQ_PREAUTH` attribute.

Where an exception is necessary, it should be documented, reviewed and protected with an appropriately strong password.

## Apply the Principle of Least Privilege

The relationship between Account Operators and Exchange Windows Permissions was a critical part of the attack.

Account Operators having GenericAll over Exchange Windows Permissions provided more control than was appropriate for a group with potentially sensitive domain relationships.

Organisations should review delegated permissions and ensure that groups only have the rights required to perform their intended administrative responsibilities.

Broad permissions such as GenericAll should be avoided over sensitive groups unless there is a clear operational justification.

This does not mean all delegation should be removed. Active Directory often requires delegated administration. The objective is to make that delegation specific, limited and regularly reviewed.

## Review WriteDACL and WriteOwner Permissions

WriteDACL and WriteOwner can be extremely powerful when assigned over sensitive Active Directory objects.

An attacker who obtains these permissions may be able to change an object's access controls or ownership and grant themselves additional privileges.

Administrators should regularly review permissions on:

- The domain root object.
- Privileged groups.
- Organisational units containing sensitive accounts.
- Other critical Active Directory objects.

Only explicitly trusted administrative principals should have these permissions where they are genuinely required.

## Restrict DCSync Permissions

Directory replication rights should be limited to legitimate Domain Controllers and other explicitly authorised principals that require them.

Administrators should regularly audit:

- `DS-Replication-Get-Changes`
- `DS-Replication-Get-Changes-All`
- `DS-Replication-Get-Changes-In-Filtered-Set`

Unexpected accounts with these permissions should be investigated immediately.

Organisations should also monitor replication activity for requests originating from unusual accounts or systems.

## Monitor Privileged Group Membership Changes

The ability to modify group membership was an important part of the attack.

Organisations should monitor changes to sensitive groups and investigate unexpected additions or removals.

Relevant Windows Security event IDs include:

- **4728:** A member was added to a security-enabled global group.
- **4732:** A member was added to a security-enabled local group.
- **4756:** A member was added to a security-enabled universal group.
- **5136:** A directory service object was modified.

These events are useful when the appropriate auditing policies are enabled and the logs are collected and reviewed.

## Secure Service Accounts

Service accounts should use strong, unique passwords and should only have the permissions necessary for their intended functions.

Where appropriate, organisations should consider Group Managed Service Accounts (gMSAs), which help manage service-account passwords automatically.

Regular reviews should identify service accounts with unnecessary privileges, weak passwords or insecure authentication configurations.

## Monitor and Restrict Remote Administration

Remote administration services such as WinRM should be accessible only to authorised users and trusted management systems.

Although WinRM was not the underlying privilege-escalation vulnerability in this machine, restricting remote administration access can reduce opportunities for unauthorised access and lateral movement.

Organisations should enforce appropriate authentication, network restrictions and logging for remote management services.

---

# Conclusion

Forest was a useful demonstration of how Active Directory misconfigurations can create a path from a low-privileged domain account to full domain compromise.

The assessment began with Nmap reconnaissance and SMB enumeration, which helped identify domain usernames.

I then discovered that `svc-alfresco` was vulnerable to AS-REP roasting. By extracting and cracking the AS-REP hash, I recovered the account's password and obtained initial access through Evil-WinRM.

After gaining access, I used BloodHound to analyse the domain and identify a privilege-escalation path involving Account Operators, Exchange Windows Permissions and the domain object's DACL.

I created a new domain account, added it to the relevant group and used PowerView to assign DCSync permissions.

With those permissions in place, Impacket's `secretsdump.py` successfully retrieved domain password hashes, including the Administrator NTLM hash.

Finally, I used Pass-the-Hash to authenticate as Administrator and retrieve the root flag.

The most important lesson from this machine is that Active Directory security is not only about protecting privileged accounts. Group relationships, delegated permissions, service-account configurations and directory replication rights must all be carefully controlled.

A single excessive permission can become significantly more dangerous when combined with weaknesses elsewhere in the domain.
