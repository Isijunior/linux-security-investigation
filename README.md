\# Linux Security Investigation



A beginner-level, hands-on Linux security investigation project using Ubuntu Linux and Kali Linux in an isolated virtual lab.



\## Project Overview



This project demonstrates basic Linux security investigation techniques from a Security Operations Centre (SOC) perspective.



The investigation involved examining authentication logs, reviewing SSH login activity, checking user accounts and administrative privileges, analysing file permissions, identifying SUID executables, and inspecting running processes.



The goal was to understand how a junior security analyst can investigate Linux security events, identify potentially risky configurations, and recommend appropriate security improvements.



\## Objectives



\- Perform basic Linux system reconnaissance.

\- Investigate authentication logs and SSH login activity.

\- Identify repeated failed SSH login attempts.

\- Review user accounts, group memberships, and administrative privileges.

\- Examine file ownership and permissions.

\- Identify SUID-enabled executables.

\- Inspect running system processes.

\- Document security findings and recommendations.



\## Lab Environment



| Component | Details |

|---|---|

| Host OS | Windows 11 |

| Virtualisation | Oracle VirtualBox |

| Analyst Machine | Kali Linux |

| Target Machine | Ubuntu 26.04.1 LTS |

| Network | Isolated Host-only Network |

| SSH | Remote connection from Kali to Ubuntu |



\## Tools and Commands Used



\*\*Linux system reconnaissance\*\*

\- `hostname`

\- `whoami`

\- `uname -a`

\- `cat /etc/os-release`

\- `uptime`

\- `who`



\*\*Authentication and SSH investigation\*\*

\- `grep`

\- `tail`

\- `sudo`

\- `ssh`



\*\*User and privilege investigation\*\*

\- `id`

\- `sudo -l`

\- `getent passwd`



\*\*File permissions and ownership\*\*

\- `ls -l`

\- `stat`

\- `chmod`



\*\*SUID and process inspection\*\*

\- `find`

\- `ps aux`



\## Key Findings



\- Identified three deliberately generated failed SSH password attempts against the test `analyst` account.

\- Identified successful SSH authentication records from the Kali workstation.

\- Discovered that the `analyst` account had unrestricted sudo privileges.

\- Identified membership in security-relevant groups, including `sudo`, `adm`, and `lxd`.

\- Found that the examined files initially had permissions of `0664`, allowing other users to read them.

\- Remediated the permissions on `secret.txt`, changing them to `0660`.

\- Identified 11 SUID-enabled executables for security review.

\- Inspected running processes and found no immediately obvious suspicious process in the displayed snapshot.



\## Screenshots and Evidence



Screenshots documenting the investigation are available in the `screenshots` directory.



They include evidence of:



\- System reconnaissance and authentication log investigation.

\- SSH authentication testing.

\- User account and privilege inspection.

\- File permission and ownership analysis.

\- SUID executable discovery.

\- Running process inspection.

\- File permission remediation.



\## Project Documentation



For the detailed investigation process, findings, limitations, and security recommendations, see:



\[`investigation-report.md`](investigation-report.md)



\## Security and Ethical Considerations



All activities were performed on virtual machines controlled by me in an isolated lab environment.



The failed SSH authentication attempts were deliberately generated for testing purposes. No external systems or unauthorised accounts were targeted.



\## Skills Demonstrated



Linux administration fundamentals, authentication log analysis, SSH investigation, user and privilege management, file permission analysis, process inspection, basic security remediation, and technical documentation.



\## Conclusion



This project provided practical experience investigating Linux security events and configurations using command-line tools.



It strengthened my understanding of how Linux systems can be examined from a junior SOC analyst perspective and how investigation findings can inform security recommendations.

