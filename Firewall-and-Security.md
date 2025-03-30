# Firewall and Security Basics in Linux


## 🔒 **1. Introduction to Linux Security**

Linux is known for its robust security, but like any system, it needs to be properly configured and maintained to keep it secure. This section will introduce you to basic security concepts, including the importance of a firewall, securing your system, and using tools to protect it from threats.

### 📚 **Why is Security Important?**
- **Protection Against Threats**: Linux systems are often targeted by hackers or malicious software. Proper security measures help prevent unauthorized access.
- **Data Integrity**: Security ensures that your data remains safe and unchanged from unauthorized users or programs.
- **System Availability**: A secure system helps ensure your services remain available without downtime from attacks.

---

## 🔐 **2. Understanding Firewalls**

A **firewall** is a network security system that monitors and controls incoming and outgoing network traffic. It is typically used to prevent unauthorized access to or from a private network.

### 📚 **Types of Firewalls**
- **Packet Filtering Firewalls**: These firewalls check packets against a set of rules and filter based on the source and destination addresses, protocols, and ports.
- **Stateful Firewalls**: They track the state of network connections (e.g., whether a connection is new, established, or closed).
- **Application Firewalls**: These firewalls inspect traffic at the application layer and can block specific types of traffic, such as HTTP or FTP.

---

## ⚙️ **3. Configuring a Basic Firewall in Linux Using `ufw`**

`ufw` (Uncomplicated Firewall) is a user-friendly front-end for managing firewall rules in Linux, primarily designed for ease of use. It works on top of `iptables`, which is a more complex, low-level firewall tool.

### 📚 **Installing `ufw`**
Most Linux distributions come with `ufw` pre-installed. However, if it is not installed on your system, you can install it with the following command:

```bash
sudo apt install ufw   # On Debian/Ubuntu-based systems
sudo yum install ufw   # On CentOS/RHEL systems
```

### 📚 **Basic Commands for `ufw`**

- **Enable the Firewall**: This activates `ufw` with default settings.

  ```bash
  sudo ufw enable
  ```

- **Check the Firewall Status**: Use this command to see if `ufw` is active and view the current rules.

  ```bash
  sudo ufw status
  ```

- **Allow/Block Specific Ports**: You can allow or block incoming connections based on specific ports.

  ```bash
  sudo ufw allow 22      # Allow SSH (port 22)
  sudo ufw deny 80       # Block HTTP (port 80)
  ```

- **Allow/Block Specific IP Addresses**: You can allow or deny connections from specific IP addresses.

  ```bash
  sudo ufw allow from 192.168.1.100   # Allow access from a specific IP
  sudo ufw deny from 192.168.1.100    # Deny access from a specific IP
  ```

- **Disable the Firewall**: If you want to disable `ufw`, you can use this command.

  ```bash
  sudo ufw disable
  ```

- **Reset the Firewall to Default**: If you make too many changes and want to reset the rules, you can use:

  ```bash
  sudo ufw reset
  ```

---

## 🛡️ **4. Advanced Firewall Configuration with `iptables`**

While `ufw` is easy to use, `iptables` offers more granular control over firewall rules and is ideal for advanced users. `iptables` operates at a lower level, allowing you to set up custom rules for more specific traffic control.

### 📚 **Basic `iptables` Commands**

- **View Current Rules**: To see the current firewall rules, use:

  ```bash
  sudo iptables -L
  ```

- **Allow Incoming Traffic on a Specific Port**: To allow HTTP traffic (port 80):

  ```bash
  sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT
  ```

- **Block Incoming Traffic on a Specific Port**: To block incoming SSH traffic (port 22):

  ```bash
  sudo iptables -A INPUT -p tcp --dport 22 -j REJECT
  ```

- **Save the Rules**: After configuring `iptables`, you must save the rules to ensure they persist after a reboot.

  ```bash
  sudo iptables-save > /etc/iptables/rules.v4
  ```

- **Delete a Rule**: To remove a specific rule, you can use:

  ```bash
  sudo iptables -D INPUT -p tcp --dport 22 -j REJECT
  ```

---

## 🛡️ **5. Securing SSH Access**

One of the most common attack points on a Linux server is the SSH (Secure Shell) service. Here are some basic steps to secure SSH access:

### 📚 **1. Change the Default SSH Port**

By default, SSH listens on port 22. Changing this to a non-standard port can make your server less vulnerable to automated attacks.

#### How to Change the Port:
- Open the SSH configuration file:

  ```bash
  sudo nano /etc/ssh/sshd_config
  ```

- Find the line that says `#Port 22` and change it to a different number (e.g., `Port 2222`).
- Restart the SSH service:

  ```bash
  sudo systemctl restart sshd
  ```

### 📚 **2. Disable Root Login**

Allowing root login over SSH is a security risk. You can disable root login by editing the SSH configuration file.

#### Steps to Disable Root Login:
- Open the SSH configuration file:

  ```bash
  sudo nano /etc/ssh/sshd_config
  ```

- Find the line `PermitRootLogin yes` and change it to `PermitRootLogin no`.
- Restart the SSH service:

  ```bash
  sudo systemctl restart sshd
  ```

### 📚 **3. Use SSH Keys Instead of Passwords**

Using SSH keys is much more secure than relying on passwords. Here's how to set it up:

#### Steps to Set Up SSH Key Authentication:
1. Generate an SSH key pair on your local machine:

   ```bash
   ssh-keygen -t rsa
   ```

2. Copy the public key to the server:

   ```bash
   ssh-copy-id user@yourserver.com
   ```

3. Test the connection:

   ```bash
   ssh user@yourserver.com
   ```

   Now, SSH will authenticate using the key instead of a password.

---

## 🔍 **6. Regular System Updates**

One of the most important aspects of maintaining a secure system is keeping your software up to date. Security vulnerabilities are regularly patched in new updates.

### 📚 **Update Your System Regularly**

- **Debian/Ubuntu**:

  ```bash
  sudo apt update
  sudo apt upgrade
  ```

- **CentOS/RHEL**:

  ```bash
  sudo yum update
  ```

Regularly check for and install updates to ensure that your system remains secure.

---

## ⚠️ **7. Configuring SELinux (Security-Enhanced Linux)**

**SELinux** is an additional layer of security that controls how processes and users interact with the system. It provides mandatory access control (MAC), which enforces the security policies and limits what different programs can do.

### 📚 **Basic SELinux Commands**

- **Check the SELinux status**:

  ```bash
  getenforce
  ```

  Output will be either `Enforcing`, `Permissive`, or `Disabled`.

- **Change the SELinux mode**:

  ```bash
  sudo setenforce 0   # Set to Permissive mode
  sudo setenforce 1   # Set to Enforcing mode
  ```

- **View SELinux Context of a File**:

  ```bash
  ls -Z /path/to/file
  ```

---

## 🛡️ **8. Security Best Practices**

- **Regularly Update Your System**: Apply security patches as soon as they are available.
- **Use Strong Passwords**: Ensure that all users have strong, unique passwords.
- **Limit User Privileges**: Use `sudo` to limit users' administrative privileges and enforce the principle of least privilege.
- **Install Intrusion Detection Systems (IDS)**: Tools like `fail2ban` or `AIDE` help detect and mitigate suspicious activity.
- **Backup Important Data**: Regular backups help ensure data recovery in case of a security breach.

