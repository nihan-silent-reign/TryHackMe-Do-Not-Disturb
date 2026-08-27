# TryHackMe-Do-Not-Disturb
This is my write-up for the Do Not Disturb room on TryHackMe. The attack involved chaining multiple vulberabilities.

NMAP -> HTTP Login Page -> NoSQL Injection -> Authentication Bypass -> EJS SSTI -> Command Execution -> User Access -> Node.js Process Enumeration -> CVE-2024-21892 -> Privilege Escalation -> Root Flag

# 1.RECONNAISANCE

I started by scanning the target machine with Nmap.
nmap -sC -sV <target_ip>
The scan revealed two open ports:
22/tcp SSH
80/tcp HTTP
Port 80 hosted a login page, while port 22 was running SSH


# 2. Authentication Bypass - NoSQL Injction

The login page already provided the username, but I needed the password.
Since the application appeared to use a NoSQL database, I tested the login functionality for NoSQL injection.
I intercepted the login request using Burp Suite and modified the password parameter to :
    password[$ne]=test01
The $ne operator means "not equal".
The application accepted the modified request and authenticated me as the attender user.
This demonstrated a NoSQL injection authentication bypass.

# 3.Server-Side Template Injection

After logging in as attendant, I found a page containing an EJS template:
<%=guest %>
I teste whether the template was evaluating user-controlled input by replacing the value with:
<%=7*7%>
The application returned: 49
This confirmed that the input was being evaluated as an EJS template expression. This is a form of Server-Side template Injection(SSTI)


# 4.Command Execution

Since EJS expressions are evaluated as JavaScript, I tested whether Node.js functionality could be abused to execute operating-system commands.
The following payload was used: 
<%=global.process.mainModule.require('child_process').execSync('whoami') %>
The application returned: poolside
This confirmed command execution as the poolside user.
I then used the available access to obtain the user.txt flag
I provided a reverse shell command instead of whoami. 
Got the reverse shell

# 5.Enumerating Running processes

Next, I enumerated running processes: ps aux
Among the running processes, I found :
/usr/bin/node --inspect=127.0.0.1:9229 processor.js
The important part was:
--inspect=127.0.0.1:9229
This indicates that the Node.js Inspector/Debugger was enabled and listening on localhost port 9229,
The Node.js process was therefore worth investigating further.


# 6.Node.js Vulnerability-CVE-2024-21892

I investigated the Node.js installing and identified CVE-2024-21892 as a potentially relevant vulnerability.
CVE-2024-21892 is a Linux-specific Node.js vulnerability involving environment-variable handling and Linux capabilities, which can lead to code injection and privilege escalation under the affected conditions.
I used the provided/public exploit code in /tmp against the vulnerable environment.
The exploit allowed me to escalate privileges.


# 7.Identifying the Disk Partition

After obtaining elevated privileges, I used: lsblk
This allowed me to identify the relevant disk partition:
/dev/nvme0n1p1

# 8.Accessing the Root filesystem

I then used debugfs to inspect the filesystem:
debugfs -R "ls /root" /dev/nvme0n1p1
This allowed me to access the /root directory on the filesystem.
I was able to retrieve:
root.txt
This completed the room.


### KEY LESSON LEARNED ###

- Nmap can identify exposed services and provide the initial attack surface.
- Poor input validation can lead to NoSQL injection.
- User-controlled EJS expressions can result in SSTI
- SSTI can sometimes be escalated to remote command execution.
- Ps aux is useful for discovering interesting processes running on a target.
- Node.js --inspect enables the Node.js Inspector/Debugging interface.
- Linux capabilities can create security boundaries that differ from traditional root/non-root permissions.
- Vulnerability chaining can turn several seemingly minor issues into a complete compromise.

### CONCLUSION ###
The Do Not Disturb room demonstrated how multiple vulnerabilities can be chained together.
The initial NoSQL injection provided access to the application, the EJS SSTI provided command execution, and enumeration of the system revealed a vulnerable Node.js environment that could be leveraged for privilege escalation.
This was a useful exercise in understanding how web vulnerabilities, application internals, process enumeration, and Linux privilege escalation can work together during a penetration test.
