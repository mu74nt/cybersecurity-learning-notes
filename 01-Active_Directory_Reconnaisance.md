# Black-Box Penetration Testing: Active Directory Reconnaissance

## 1. Network Discovery

The first step in a Black-Box penetration test is network discovery. During this phase, we identify reachable hosts, exposed ports, and potentially vulnerable services.

Although Nessus and other vulnerability scanners can help identify exposed services and known vulnerabilities, Nmap is an excellent starting point. It is also included by default in Kali Linux.

### TCP Port Discovery

```bash
sudo nmap -sS -p- --open -n -Pn <IP> -oN allPorts
```

**Command breakdown:**

- `-sS`: Performs a TCP SYN scan.
- `-p-`: Scans all TCP ports (1–65535).
- `--open`: Displays open or potentially open ports.
- `-n`: Disables DNS resolution.
- `-Pn`: Skips host discovery and treats the target as online.
- `-oN allPorts`: Saves the results in normal output format.

After identifying open ports, perform targeted service and version detection.

### Service Enumeration

```bash
sudo nmap -sC -sV -p 53,88,135,139,389,445,464,636,3268,3269 <IP> -oN serviceEnumeration
```

**Command breakdown:**

- `-sC`: Executes Nmap's default NSE scripts.
- `-sV`: Attempts to identify service versions.
- `-p`: Specifies the ports to scan.

The ports listed above are commonly associated with Windows networking and Active Directory services.

| Port | Service | Description |
|---|---|---|
| 53 | DNS | Domain Name System |
| 88 | Kerberos | Authentication protocol |
| 135 | MSRPC | Microsoft Remote Procedure Call |
| 139 | NetBIOS-SSN | NetBIOS Session Service |
| 389 | LDAP | Lightweight Directory Access Protocol |
| 445 | SMB | Server Message Block |
| 464 | Kerberos Password Change | Password management |
| 636 | LDAPS | LDAP over TLS |
| 3268 | Global Catalog | Active Directory Global Catalog |
| 3269 | Global Catalog SSL | Global Catalog over TLS |

The presence of these ports does not automatically confirm that a host is a Domain Controller. Other Windows servers and domain-joined systems may expose several of these services.

The next steps depend on the discovered ports, service versions, and available information.

In particular, SMB (TCP/445) should receive attention during the enumeration phase because it may expose shared resources, authentication information, and other useful details about the target environment.

## 2. SMB Share Enumeration Without Credentials

When TCP port 445 is exposed, SMB enumeration should be performed to identify accessible network shares and determine whether anonymous or guest access is permitted.

In Windows enterprise environments, SMB shares may be hosted on different types of systems, including:

- **File Servers:** May contain shared documents, backups, scripts, configuration files, and departmental resources.
- **Domain Controllers:** May expose domain-related shares, such as SYSVOL and NETLOGON.
- **Application Servers:** May contain application data, deployment files, and configuration information.
- **Workstations:** May expose locally shared directories or other resources.

An exposed SMB service does not necessarily mean that anonymous access is permitted. However, misconfigured permissions or enabled guest access may allow unauthenticated users to enumerate or access shared resources.

### Enumerating SMB Shares with SMBMap

SMBMap can be used to enumerate available SMB shares and identify their access permissions.

Example:

```bash
smbmap -H <TARGET_IP> -u '' -p ''
```

**Parameters:**

- `-H`: Specifies the target host IP address.
- `-u ''`: Attempts authentication using an empty username.
- `-p ''`: Supplies an empty password.

Depending on the server configuration, SMBMap may identify accessible shares and report their permissions, such as READ or WRITE.

### Enumerating SMB Shares with SMBClient

Samba's `smbclient` utility provides another approach to enumerate SMB shares without supplying credentials.

Example:

```bash
smbclient -L //<TARGET_IP>/ -N -U ''
```

**Parameters:**

- `-L`: Lists available SMB shares on the target server.
- `-N`: Suppresses the password prompt.
- `-U ''`: Specifies an empty username.

If a share allows anonymous access, we can attempt to connect to it directly:

```bash
smbclient //<TARGET_IP>/<SHARE_NAME> -N -U ''
```

Once connected, useful interactive commands include:

- `ls`: Lists files and directories.
- `cd`: Changes the current directory.
- `pwd`: Displays the current remote directory.
- `get`: Downloads a file.
- `quit`: Terminates the SMB session.

### What Should We Look For?

During the assessment, pay particular attention to:

- Configuration files containing credentials or connection strings.
- Backup files and database exports.
- Scripts containing hardcoded passwords or service credentials.
- Sensitive documents and internal operational information.
- Deployment packages and application configuration files.
- Excessive write permissions on shared directories.

**Methodological considerations:**

- Test anonymous and guest access separately when necessary.
- Distinguish between share-level permissions and filesystem-level permissions.
- Do not assume that an accessible share allows unrestricted access to all its contents.
- Validate whether discovered permissions allow reading, writing, or modifying files.
- Avoid downloading sensitive information unless explicitly authorized and necessary to demonstrate impact.

**Important distinction:** Anonymous SMB access, guest access, and authenticated domain-user access are different security configurations. A successful connection without supplying a password does not necessarily prove that the server allows a true null session.

For example, SYSVOL and NETLOGON are normally readable by authenticated domain users. Their accessibility does not automatically constitute a vulnerability. The relevant question is whether access is possible without authentication or whether sensitive information is exposed beyond the intended permissions.

## 3. Username Enumeration and OSINT

Before conducting authentication security assessments, we should establish a list of valid usernames.

One approach is to perform Open Source Intelligence (OSINT) research. Publicly available information, such as corporate websites, LinkedIn profiles, and employee directories, can help identify potential username patterns and organizational email conventions.

However, publicly identified names should be considered potential usernames until their validity has been confirmed.

### Identifying the Domain Name

NetExec can help enumerate information exposed through SMB services.

Example:

```bash
netexec smb <DOMAIN_CONTROLLER_IP>
```

Depending on the server configuration and the information exposed, the output may provide useful details about the target, including its domain, hostname, and operating system.

Anonymous or unauthenticated access may expose additional information, depending on the SMB configuration.

## 4. Kerberos Username Enumeration with Kerbrute

After building an initial username list, we can use Kerbrute to validate potential domain accounts through Kerberos.

**Repository:**

https://github.com/ropnop/kerbrute

### Installation

Clone the repository:

```bash
git clone https://github.com/ropnop/kerbrute.git
cd kerbrute
```

Install the required Go development tools and compile the project following the repository's instructions.

Alternatively, download a precompiled binary from the project's official GitHub releases.

### User Enumeration

Example:

```bash
./kerbrute_linux_amd64 userenum \
    --dc X.X.X.X \
    -d example.local \
    users.txt
```

**Parameters:**

- `userenum`: Executes the username enumeration function.
- `--dc`: Specifies the Domain Controller IP address.
- `-d`: Specifies the Active Directory domain.
- `users.txt`: Contains the candidate usernames.

The output identifies usernames that Kerbrute successfully validates through Kerberos responses.

Keep in mind that enumeration results should be interpreted in the context of the domain configuration and Kerberos behavior.

## 5. Password Security Assessment

Password spraying is an authentication attack technique commonly used during Active Directory security assessments to identify accounts configured with weak or commonly used passwords.

Unlike traditional brute-force attacks, which attempt multiple passwords against a single account, password spraying tests a limited number of candidate passwords against multiple user accounts.

This approach reduces the likelihood of triggering account lockout policies, although it does not eliminate the risk of detection or account lockouts.

Before conducting this assessment, it is essential to review the organization's password policies and account lockout configuration.

Consider the following factors:

- **Minimum password length:** Minimum number of characters required for user passwords.
- **Password complexity requirements:** Requirements regarding uppercase letters, lowercase letters, numbers, and special characters.
- **Password expiration policies:** Whether passwords expire periodically and whether password history restrictions are enforced.
- **Account lockout thresholds:** Number of failed authentication attempts allowed before an account is locked.
- **Lockout observation window:** Period during which failed authentication attempts are counted toward the lockout threshold.
- **Authentication monitoring:** Detection mechanisms and security controls designed to identify suspicious authentication patterns.

A password such as `Enterprise2026!` illustrates a common organizational password pattern: a company-related term combined with a year and a special character.

This is merely an illustrative example and should not be interpreted as evidence that a particular organization uses this password or pattern.

### Password Spraying with Kerbrute

Kerbrute can be used to perform password spraying against Active Directory environments through Kerberos authentication.

The following command attempts to authenticate multiple accounts using the same candidate password:

```bash
./kerbrute_linux_amd64 passwordspray \
    -d domain.local \
    --dc X.X.X.X \
    users.txt \
    'Enterprise2026!'
```

**Parameters:**

- `passwordspray`: Specifies the password spraying operation.
- `-d`: Specifies the Active Directory domain.
- `--dc`: Specifies the IP address of the Domain Controller.
- `users.txt`: Contains the list of target usernames.
- `Enterprise2026!`: Candidate password tested against the accounts.

**Methodological considerations:**

- Obtain explicit authorization before performing authentication testing.
- Validate the account lockout policy and establish an acceptable testing threshold.
- Coordinate with the organization's security team when required.
- Use a controlled testing rate and monitor authentication responses.
- Stop testing if unexpected account lockouts or service disruptions occur.

A successful authentication attempt indicates that the tested credentials are valid. However, additional assessment is required to determine the account's privileges, exposure, and potential security impact.

## 6. Kerberos Attack Surface Assessment

Kerberos provides several opportunities for security assessment in Active Directory environments.

Three important areas to evaluate are Kerberoasting, AS-REP Roasting, and the configuration of Kerberos authentication.

### Kerberoasting

Kerberoasting is an Active Directory attack technique that targets domain accounts associated with Service Principal Names (SPNs).

In Kerberos authentication, clients request Ticket Granting Service (TGS) tickets to access services registered in Active Directory.

A domain user can request service tickets for accounts associated with SPNs without requiring administrative privileges.

The returned TGS ticket contains service-account-related encrypted material. Depending on the encryption type and the strength of the account password, this material may be susceptible to offline password-cracking attempts.

This technique does not require direct interaction with the target service or repeated authentication attempts against the Domain Controller during the cracking phase.

#### Identifying and Requesting Service Tickets

Impacket provides the `GetUserSPNs.py` script, which can be used to identify accounts associated with SPNs and request their corresponding TGS tickets.

Example:

```bash
impacket-GetUserSPNs \
    'domain.local/username' \
    -dc-ip X.X.X.X \
    -request
```

**Parameters:**

- `domain.local`: Specifies the Active Directory domain.
- `username`: Specifies a valid domain user account.
- `-dc-ip`: Specifies the IP address of the Domain Controller.
- `-request`: Requests TGS tickets for the identified SPN-associated accounts.

The command requires valid domain credentials and appropriate network connectivity to the Domain Controller. Elevated privileges are not generally required to request service tickets.

#### Offline Password Cracking

The resulting Kerberos ticket material can be saved and processed using password-cracking tools such as:

- Hashcat.
- John the Ripper.

The objective is to recover the plaintext password associated with the service account by performing offline password-cracking attempts against the extracted ticket material.

The feasibility of recovering the password depends on several factors:

- **Password complexity:** Weak or predictable passwords are more susceptible to cracking.
- **Password length:** Longer passwords generally increase the computational effort required.
- **Encryption type:** Different Kerberos encryption types have different security properties and cracking characteristics.
- **Password composition:** Predictable patterns and dictionary-based passwords can significantly reduce cracking difficulty.

Kerberoasting does not exploit a vulnerability in the Kerberos protocol itself. It takes advantage of the way service tickets are encrypted and the possibility of conducting offline password-cracking attempts against their encrypted material.

### AS-REP Roasting

AS-REP Roasting targets Active Directory accounts configured without the Kerberos pre-authentication requirement.

By default, Kerberos requires users to prove knowledge of their password before the Domain Controller issues an Authentication Service Response (AS-REP).

However, when the `DONT_REQ_PREAUTH` attribute is enabled for an account, the Domain Controller may return an AS-REP response without requiring prior authentication.

This response contains encrypted material that can be extracted and subjected to offline password-cracking attempts.

Unlike Kerberoasting, AS-REP Roasting does not require an account associated with a Service Principal Name (SPN).

#### Identifying and Requesting AS-REP Responses

Impacket provides the `GetNPUsers.py` script to identify accounts that do not require Kerberos pre-authentication and request their corresponding AS-REP material.

Example:

```bash
impacket-GetNPUsers domain.local/ \
    -no-pass \
    -usersfile users.txt \
    -dc-ip X.X.X.X
```

**Parameters:**

- `domain.local/`: Specifies the target Active Directory domain. No username is supplied because the operation does not require authenticated domain credentials.
- `-no-pass`: Prevents Impacket from requesting a password.
- `-usersfile users.txt`: Specifies a file containing candidate domain usernames.
- `-dc-ip`: Specifies the IP address of the Domain Controller.

**Why was this command added?**

AS-REP Roasting is particularly relevant during Black-Box penetration tests because it can be performed without previously obtaining valid domain credentials.

After collecting potential usernames through OSINT, SMB enumeration, or Kerberos username enumeration, we can use this technique to identify accounts that do not require pre-authentication.

If an account is configured with `DONT_REQ_PREAUTH`, the Domain Controller may return the corresponding AS-REP material, which can then be used for offline password-cracking attempts.

The resulting output may contain data in a format compatible with tools such as Hashcat or John the Ripper.

**Methodological considerations:**

- A valid domain username is required to test an account.
- Valid domain credentials are not required for this unauthenticated approach.
- Only accounts configured without Kerberos pre-authentication are susceptible to this specific technique.
- Obtaining an AS-REP response does not automatically mean that the account password can be recovered.
- Password strength and the encryption type influence the feasibility of offline cracking.

### Kerberoasting vs. AS-REP Roasting

| Characteristic | Kerberoasting | AS-REP Roasting |
|---|---|---|
| Target | Accounts associated with SPNs | Accounts without Kerberos pre-authentication |
| Domain credentials | Required | Not required |
| Administrative privileges | Not required | Not required |
| Main artifact | TGS ticket material | AS-REP response material |
| Cracking method | Offline | Offline |

These techniques target different Kerberos configurations and should not be confused.

## 7. NTLM and Name-Resolution Assessment with Responder

Responder is a tool used to assess exposure to LLMNR (Link-Local Multicast Name Resolution), NBT-NS (NetBIOS Name Service), and other name-resolution and authentication-related mechanisms.

In certain network configurations, Windows clients may attempt to resolve names through broadcast or multicast protocols when DNS resolution fails.

Responder can impersonate network services and respond to certain name-resolution requests, potentially causing clients to initiate authentication against an attacker-controlled system.

During these interactions, Responder may capture NTLM challenge-response material, commonly referred to as NetNTLMv1 or NetNTLMv2.

The captured material can subsequently be analyzed through offline password-cracking attempts.

### Running Responder

Before executing Responder, identify the network interface connected to the target network.

Example:

```bash
ip addr
```

Once the appropriate interface has been identified, Responder can be executed using:

```bash
sudo responder -I eth0 -dw
```

**Parameters:**

- `-I eth0`: Specifies the network interface used to listen for network traffic.
- `-d`: Enables DHCP poisoning functionality.
- `-w`: Enables the WPAD rogue proxy server.

Responder also enables its applicable name-resolution poisoning and rogue service functionality according to its configuration.

**Why was this command added?**

During a Black-Box assessment, an attacker may obtain access to an internal network without possessing valid domain credentials.

In this situation, Responder can help evaluate whether domain-joined clients are susceptible to name-resolution poisoning and whether they disclose NTLM challenge-response material when interacting with unauthorized services.

This provides an additional assessment vector that does not initially require valid domain credentials.

**Methodological considerations:**

- Responder generally requires access to the same Layer 2 network segment as the clients being assessed for broadcast and multicast name-resolution poisoning.
- The `-d` option enables DHCP-related poisoning functionality and may interfere with legitimate DHCP infrastructure.
- The `-w` option enables WPAD functionality, which can influence client proxy configuration and authentication behavior.
- DHCP and WPAD functionality should only be enabled when explicitly authorized and when their potential impact has been evaluated.
- If DHCP functionality is not part of the assessment, consider using `-w` without `-d`.

### Understanding Captured NTLM Material

When a client attempts to authenticate to a service controlled by Responder, the tool may capture an NTLM challenge-response exchange.

The captured material can be analyzed using password-cracking tools such as:

- Hashcat.
- John the Ripper.

**Important distinction:** Captured NetNTLMv1 or NetNTLMv2 challenge-response material is not equivalent to obtaining the user's NT password hash.

Recovering the original password depends on factors such as password complexity, password length, protocol version, and available computational resources.

Furthermore, successful capture does not necessarily mean that the credentials can be recovered or reused.

## 8. Conclusion

Active Directory reconnaissance in a Black-Box penetration test involves several complementary techniques.

Network discovery, SMB share enumeration, OSINT, username validation, password security assessments, Kerberos analysis, and NTLM-related assessments help build an understanding of the organization's exposed attack surface.

The objective is not simply to execute tools or collect information, but to identify potential attack paths, validate security weaknesses, and evaluate their impact within the authorized assessment scope.
