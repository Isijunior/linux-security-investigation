\# Linux Security Investigation Report



\## 1. Project Overview



This project involved conducting a basic security investigation of an Ubuntu Linux server in an isolated virtual lab environment.



The investigation focused on reviewing authentication activity, SSH login attempts, user accounts, administrative privileges, file permissions, SUID executables, and running processes.



The objective was to identify potentially risky configurations, interpret security-related events, and recommend appropriate improvements.



\## 2. Lab Environment



| Component | Configuration |

|---|---|

| Host operating system | Windows 11 |

| Virtualisation software | Oracle VirtualBox |

| Analyst workstation | Kali Linux |

| Target system | Ubuntu 26.04.1 LTS |

| Network type | Host-only network |

| Network range | 192.168.56.0/24 |

| Kali IP address | 192.168.56.101 |

| Ubuntu IP address | 192.168.56.103 |

| Remote access | SSH |



The Kali workstation was used to connect to and investigate the Ubuntu target server. Both virtual machines communicated through an isolated host-only network.



\## 3. Investigation Activities



\### 3.1 System Reconnaissance



Initial reconnaissance was performed to understand the target system and its current operating environment.



Commands used included:



\- `hostname` – identified the system hostname.

\- `whoami` – identified the current user.

\- `uname -a` – displayed kernel and system information.

\- `cat /etc/os-release` – identified the Ubuntu operating system version.

\- `uptime` – displayed system uptime and load averages.

\- `who` – checked currently logged-in sessions.



The target system was identified as an Ubuntu Linux server, with the investigation conducted using the `analyst` account.



\### 3.2 Authentication Log Investigation



The `/var/log/auth.log` file was examined to review authentication-related events and user session activity.



Commands included:



\- `sudo tail /var/log/auth.log`

\- `sudo grep "Failed" /var/log/auth.log`

\- `sudo grep "session opened" /var/log/auth.log`

\- `sudo tail -n 10 /var/log/auth.log`



The review showed authentication and session activity involving the `analyst` and `root` accounts.



Some entries containing the word "Failed" were sudo command records rather than failed SSH authentication attempts. This demonstrated the importance of using specific search terms and interpreting log entries in context.



\### 3.3 SSH Authentication Investigation



SSH was used to connect from Kali Linux to the Ubuntu server.



A controlled test was performed by deliberately entering an incorrect password three times when attempting to access the test `analyst` account.



The Ubuntu authentication log recorded three failed SSH password attempts from the Kali IP address, `192.168.56.101`, targeting the `analyst` account.



The log also contained a successful SSH login from the same Kali IP address.



This activity demonstrated how repeated authentication failures can be identified and investigated using Linux authentication logs.



\*\*Important:\*\* These failed attempts were deliberately generated during an authorised test in my own isolated lab. They were not evidence of an actual external attack or account compromise.



\### 3.4 User Account and Privilege Review



The investigation examined user identity, group membership, account information, and administrative privileges.



Commands included:



\- `whoami`

\- `id analyst`

\- `sudo -l`

\- `getent passwd`



Findings:



\- The `analyst` account had UID 1000.

\- The account belonged to several groups, including `adm`, `sudo`, and `lxd`.

\- The `sudo -l` output showed that the account could execute commands with unrestricted sudo privileges.

\- Most of the other listed accounts were system or service accounts using non-interactive shells.



The unrestricted sudo access was expected for the configured administrative lab account, but it highlighted the importance of applying the principle of least privilege in production environments.



Membership of the `lxd` group was also identified as something that should be reviewed because container-management privileges can have significant security implications depending on the configuration.



\### 3.5 Login History Review



SSH authentication records were reviewed to identify successful login events.



The investigation identified successful SSH authentication records involving the `analyst` account, including connections from localhost and previously used lab network addresses.



The `last` command was unavailable on the Ubuntu installation, and the suggested `wtmpdb` utility was not installed.



Therefore, the review of login history was limited to the available SSH authentication records rather than a complete review of all historical login sessions.



\### 3.6 File Permissions and Ownership



Files in `/home/analyst` were examined using:



\- `ls -l /home/analyst`

\- `stat secret.txt`



The files examined included:



\- `secret.txt`

\- `recovered.txt`

\- `secret.txt.enc`



The initial permissions were `0664` (`-rw-rw-r--`), meaning the owner and group could read and write the files, while other users could read them.



The ownership of the examined files was associated with the `analyst` user and group.



A permission-remediation exercise was performed using:



`chmod o-r secret.txt`



This removed read permission for other users, changing the file's permissions from `0664` to `0660`.



This demonstrated how file permissions can be adjusted to reduce unnecessary access to potentially sensitive information.



\### 3.7 SUID File Inspection



The following command was used to identify SUID executables:



`find /usr/bin -perm -4000 -type f`



The scan identified 11 files with the SUID permission bit set.



SUID allows an executable to run with the privileges of its file owner rather than simply the privileges of the user who launched it.



The presence of SUID files is not automatically a vulnerability. However, these files should be reviewed to ensure that they are legitimate, appropriately owned, and correctly configured.



The project identified these files but did not perform individual vulnerability testing or package-integrity verification.



\### 3.8 Running Process Inspection



The `ps aux` command was used to review running processes.



The visible output included normal system processes, root-owned processes, the SSH service, and processes associated with the `analyst` session.



No immediately obvious suspicious process was identified in the displayed snapshot.



However, a single process listing cannot establish that a system is completely free from malicious activity.



\## 4. Key Findings



1\. \*\*SSH authentication activity:\*\* Three deliberate failed SSH password attempts were recorded from the Kali workstation against the Ubuntu `analyst` account.

2\. \*\*Successful authentication:\*\* A successful SSH login from the same lab workstation was also recorded.

3\. \*\*Administrative privileges:\*\* The `analyst` account had unrestricted sudo privileges.

4\. \*\*Group membership:\*\* The account belonged to groups including `sudo`, `adm`, and `lxd`, which warrant privilege review.

5\. \*\*File permissions:\*\* The initial `0664` permissions allowed other users to read the examined files.

6\. \*\*Permission remediation:\*\* Read access for other users was removed from `secret.txt`, changing its permissions to `0660`.

7\. \*\*SUID executables:\*\* Eleven SUID-enabled files were identified for review.

8\. \*\*Process inspection:\*\* No immediately obvious suspicious process was identified in the process snapshot examined.



\## 5. Security Recommendations



Based on the investigation, the following recommendations were identified:



\- Monitor repeated SSH authentication failures and investigate unusual source addresses.

\- Review successful logins occurring after repeated authentication failures.

\- Apply least-privilege principles when assigning sudo access and user group memberships.

\- Restrict sensitive files so that only authorised users can access them.

\- Periodically review SUID-enabled executables and verify their legitimacy.

\- Monitor unfamiliar processes, unexpected process ownership, and unusual system activity.

\- Maintain appropriate firewall rules and SSH security configurations.



\## 6. Investigation Limitations



This was a beginner-level investigation conducted in a controlled virtual lab.



The investigation did not include a complete forensic examination, malware analysis, comprehensive network traffic analysis, or individual vulnerability testing of every SUID executable.



The `last` command was unavailable, limiting the review of historical login sessions to available authentication log records.



The process inspection was a snapshot and cannot prove that the system was entirely free from suspicious activity.



\## 7. Conclusion



This project provided practical experience investigating a Linux system from a basic security operations perspective.



It demonstrated how to inspect authentication logs, identify repeated SSH login failures, review user privileges, examine file permissions, identify SUID executables, and inspect running processes.



The investigation also demonstrated the importance of interpreting evidence carefully rather than automatically treating every unusual event as malicious.



These skills form part of the foundational work performed by junior SOC analysts and Linux security administrators.

