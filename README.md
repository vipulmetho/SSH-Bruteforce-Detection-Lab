# SSH Brute-Force Detection Lab

A beginner SOC / Blue Team home lab: scanning a target, connecting to it over SSH, and checking Linux authentication logs for failed logins.

## Objective

- Check connectivity between two virtual machines.
- Find open ports and services with Nmap.
- Log in remotely over SSH and fix a compatibility error.
- Count failed and successful SSH logins in `auth.log`.

## Lab Setup

| Machine | Role | IP address |
|---|---|---|
| Kali Linux | Testing machine | `192.168.232.137` |
| Metasploitable 2 | Target machine | `192.168.232.135` |

**Software and tools:** VMware Workstation, Ping, Nmap 7.99, OpenSSH, grep

```mermaid
flowchart LR
    K["Kali Linux<br/>192.168.232.137"] -->|"Ping, Nmap, SSH"| M["Metasploitable 2<br/>192.168.232.135"]
    M --> L["/var/log/auth.log"]
    L --> A["Log analysis with grep"]
```

## Workflow

```mermaid
flowchart TD
    A[Check connectivity] --> B[Scan services]
    B --> C[Try SSH login]
    C --> D[Fix host-key error]
    D --> E[Log in successfully]
    E --> F[Check authentication logs]
```

## 1. Connectivity Test

```bash
ping -c 4 192.168.232.135
```

All 4 packets were received with 0% packet loss.

![Ping from Kali to the target](screenshots/01-ping.png)

## 2. Service Scan

```bash
nmap -sV 192.168.232.135
```

This scans the 1,000 most common TCP ports and detects service versions. 977 ports were closed, which leaves 23 open. The main ones shown below:

| Port | Service | Version |
|---|---|---|
| 21 | FTP | vsftpd 2.3.4 |
| 22 | SSH | OpenSSH 4.7p1 |
| 23 | Telnet | Linux telnetd |
| 80 | HTTP | Apache 2.2.8 |
| 139, 445 | SMB | Samba 3.X - 4.X |
| 1524 | Bind shell | Metasploitable root shell |
| 3306 | MySQL | 5.0.51a |

![Nmap results](screenshots/02-nmap.png)

## 3. SSH Compatibility Problem

```bash
ssh msfadmin@192.168.232.135 -p 22
```

The connection failed with `no matching host key type found. Their offer: ssh-rsa,ssh-dss`. The target runs an old SSH server, and the newer Kali client does not accept these algorithms by default.

![SSH error](screenshots/03-ssh-error.png)

## 4. Successful SSH Login

```bash
ssh -o HostKeyAlgorithms=+ssh-rsa msfadmin@192.168.232.135
```

The option allows the old RSA host-key algorithm for this connection only. I used Gemini to help me find it.

![Successful login](screenshots/04-ssh-success.png)

After logging in, I ran `ls` and `cat new` to read a file on the target.

![Commands run over SSH](screenshots/05-remote-commands.png)

## 5. Log Analysis

On the target machine:

```bash
sudo grep ssh /var/log/auth.log | grep -c "Failed password"
sudo grep ssh /var/log/auth.log | grep -c "Accepted password"
```

![Failed and accepted login counts](screenshots/06-log-counts.png)

## Findings

| Item | Result |
|---|---|
| Failed password entries | 10 |
| Accepted password entries | 6 |
| Source IP of failures | Not yet extracted |
| Targeted username | Not yet extracted |
| Time window | Not yet extracted |
| Verdict | Inconclusive |

The log contains failed SSH logins. The counts cover the whole log file, so they do not show whether the failures happened close together or came from one source. That is needed before calling it a brute-force attempt.

## Detection Idea

Flag 5 or more failed logins from one IP address within a few minutes, and check whether a successful login follows.

## Recommendations

- Use SSH keys instead of passwords.
- Limit repeated attempts with a tool such as Fail2ban.
- Allow SSH only from trusted IP addresses.
- Disable unused services such as Telnet.
- Replace or upgrade outdated systems.

## What I Learned

- How to check connectivity and scan services.
- Why new SSH clients reject old algorithms.
- How Linux records SSH logins.
- A count alone is not enough to confirm an attack.

## Future Work

- Extract timestamps, usernames and source IPs.
- Write an incident report.
- Automate detection with a script or SIEM.

## Disclaimer

All testing was done in my own virtual lab for education. Do not scan or access systems without permission.

**Author:** Vipul Mehto
