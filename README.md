# Active Directory with Splunk, Kali Linux & Wazuh
## Project Overview

This project demonstrates how to set up a complete Active Directory environment and detect security threats using Splunk monitoring. The lab includes simulating a brute force attack on the Windows Target machine and analyzing the resulting security events.

### Key Concepts

**Active Directory (AD):** A service/database that records information on users, applications, groups, and other network devices. It's used for centralized monitoring through a domain controller.

## 💻Lab Environment

### Virtual Machines (5 Total)
- **Ubuntu Server** - Splunk Server (SIEM Platform)
- **Windows Server** - Active Directory Domain Controller
- **Wazuh Server** - Read logs
- **Kali Linux** - Attacker Machine
- **Windows 10** - Target Machine

![AD](./Images/labs.PNG) 


### Software Stack
- Splunk (Already Installed)
- Splunk Universal Forwarder (Already Installed)
- Sysmon (Already Installed)
- Wazuh (Already Installed)

## 🔨Step-by-Step Configuration

### 1. Network Configuration
- I already created a NAT network for VM communication
- Configured network settings for each VM to ensure seamless connectivity
![AD](./Images/network.PNG) 

### 2. Splunk Setup
- Installed and configured Splunk on Ubuntu server
- Ensured Splunk was accessible from all machines
- Configured Splunk Universal Forwarder on Windows Server and target machine for log forwarding

### 3. Active Directory Setup

#### a)Windows Server Configuration
1. Open Command Prompt and verify the server IP with `ipconfig`
2. Ping the Splunk server to verify connectivity
3. In Server Manager:
   - Click "Manage" (top left)
   - Select "Role-based or Feature-based Installation"
   - Select your server
   - Install "Active Directory Domain Services"
   - Complete the installation wizard
  
    ![AD](./Images/AD-DomainInstaller.PNG) 
4. Promote the server to a Domain Controller:
   - Click the notification flag
   - Select "Promote this server to a domain controller."
   - Create a new forest with a domain name of your choice
   - Set a password and complete installation (server will restart)

#### b)User and Organizational Unit Creation
1. Open Server Manager → Tools → "Active Directory Users and Computers"
2. Create organizational units (OUs):
   - I created "HR" and "IT" departments.
3. Create user accounts within the OUs
   - I granted administrative rights to the HR user (Orlando Bloom)
    ![AD](./Images/AD_users.PNG) 
5. Join the target Windows 10 machine to the domain. When I connect to my Target machine. I have my HR
   
![AD](./Images/Obloom.PNG) 


### 4. 💀Attack Simulation - Brute Force Attack

#### Tools Used
**Crowbar:** A Linux tool for brute force attacks against network services (SSH, RDP, VNC, etc.)

#### Setup Steps

**On Kali Linux:**
1. Navigate to wordlist directory:
   ```bash
   cd /usr/share/wordlists/
   ```

   ![AD](./Images/Rockyou.PNG)
   
3. Extract and access rockyou.txt (note: ~134MB of passwords)
4. Create a smaller password list for testing:
   ```bash
   head -n 20 rockyou.txt > password.txt
   nano password.txt
   # Add the password of one of your AD users
   ```
   ![AD](./Images/Nano_Crowbar.PNG) 

**On Windows Target Machine:**
1. Enable Remote Desktop:
   - Go to the search bar, type "This PC", right-click "This PC" → "Properties."
   - Click "Advanced system settings."
   - Go to "Remote" tab
   - Select "Allow remote connections to this computer."
   - Add authorized users
  
     ![AD](./Images/remote.PNG) 

**Back on Kali Linux**
 Execute a brute force attack against the target machine using RDP

 
#### Results
- Detected failed logon attempts (Event ID 4625) on Splunk
- Successfully identified and logged attack patterns in SIEM

## 📌Skills Demonstrated

### 1) SIEM Integration
- Configured Splunk to ingest logs from multiple sources (Windows, Linux)
- Set up centralized monitoring and log aggregation

### 2) Active Directory Management
- Deployed domain controllers
- Configured DNS, organizational units (OUs), and user accounts
- Managed user permissions and domain policies

### 3) Attack Simulation & Detection
- Executed brute force attacks using Crowbar
- Generated attack telemetry and logs
- Simulated MITRE ATT&CK techniques using Atomic Red Team
- Detected and analyzed attack patterns in real-time

### 4) Threat Detection
- Identified suspicious activity (brute force attempts, unauthorized access)
- Analyzed security events using event codes and source telemetry
- Created alerts for security anomalies.

### 5) Networking & Infrastructure
- Configured VM networks with NAT for proper communication
- Established connectivity between SIEM, domain controller, and target machines
- Verified network connectivity and log forwarding

## Future Enhancements
- Implementation of additional attack scenarios (privilege escalation, lateral movement)

## License

This project is provided for educational and authorized security testing purposes only. Unauthorized access to computer systems is illegal.

## References

- [Splunk Documentation](https://docs.splunk.com/)
- [Microsoft Active Directory](https://docs.microsoft.com/en-us/windows-server/identity/active-directory-domain-services/active-directory-domain-services)
- [Crowbar GitHub](https://github.com/jnwatson/crowbar)
- [MITRE ATT&CK Framework](https://attack.mitre.org/)
