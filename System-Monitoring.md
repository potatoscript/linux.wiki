# System Monitoring and Logs in Linux



## 🌟 **1. Introduction to System Monitoring**

System monitoring in Linux involves keeping track of various system parameters, such as CPU usage, memory usage, disk space, network activity, and running processes. By monitoring your system, you can ensure that it runs smoothly and detect any issues that could affect its performance.

### 📚 **Why Monitor Your System?**
- **Performance Optimization**: Identify resource hogs and improve system performance.
- **Troubleshooting**: Spot potential issues early, like high CPU usage or full disk space.
- **Security**: Detect unusual activity that might indicate a security issue.
- **System Health**: Ensure your system is running at optimal capacity.

---

## 🖥️ **2. Common System Monitoring Tools**

Linux provides several command-line tools to monitor the system. Here are some of the most widely used ones:

### 📚 **Top**
`top` is one of the most common commands to monitor system performance. It shows real-time information about running processes, CPU usage, memory usage, and other system statistics.

#### Example Usage:

```bash
top
```

This will open the `top` interface, showing a list of processes and their resource usage.

### 📚 **htop**
`htop` is a more user-friendly, interactive version of `top`. It shows the same information as `top` but in a more colorful and easy-to-read format. It allows you to interactively manage processes.

#### Installation (if not installed):

```bash
sudo apt-get install htop
```

#### Example Usage:

```bash
htop
```

This opens the `htop` interface, which is similar to `top` but with added features like process tree view and customizable display.

### 📚 **free**
`free` displays the amount of free and used memory in the system. This includes physical RAM and swap space.

#### Example Usage:

```bash
free -h
```

The `-h` flag provides human-readable output (e.g., GB or MB).

### 📚 **df**
`df` shows the amount of disk space used and available on your system’s mounted filesystems.

#### Example Usage:

```bash
df -h
```

The `-h` flag provides human-readable output, showing disk space in units like GB and MB.

### 📚 **du**
`du` shows the disk usage of files and directories. It is helpful for finding large files and directories.

#### Example Usage:

```bash
du -sh /home/user/
```

This command shows the total disk usage of the `/home/user/` directory.

### 📚 **vmstat**
`vmstat` (Virtual Memory Statistics) provides information about processes, memory, paging, block IO, traps, and CPU activity.

#### Example Usage:

```bash
vmstat 5
```

This command updates the statistics every 5 seconds.

### 📚 **iostat**
`iostat` provides statistics about CPU usage and I/O devices (e.g., disk, network).

#### Example Usage:

```bash
iostat
```

---

## 🔍 **3. Monitoring Network Activity**

### 📚 **netstat**
`netstat` shows network connections, routing tables, interface statistics, masquerade connections, and multicast memberships.

#### Example Usage:

```bash
netstat -tuln
```

This shows the open ports and listening services on your machine.

### 📚 **ss**
`ss` is a utility to investigate sockets, providing detailed information about network connections, similar to `netstat`, but with more features and better performance.

#### Example Usage:

```bash
ss -tuln
```

This shows open TCP and UDP ports.

### 📚 **ping**
`ping` tests network connectivity to another host. It helps determine whether a machine can reach another machine on the network.

#### Example Usage:

```bash
ping google.com
```

This sends ICMP echo requests to `google.com` and shows the response time.

---

## 📜 **4. System Logs in Linux**

Linux logs various system activities, which can be helpful for troubleshooting issues or understanding system behavior. The logs are stored in the `/var/log` directory.

### 📚 **Common Log Files**

- **/var/log/syslog**: General system logs, including startup messages and system events.
- **/var/log/auth.log**: Authentication logs (login attempts, sudo usage).
- **/var/log/dmesg**: Kernel logs, showing messages from the kernel.
- **/var/log/kern.log**: Kernel-specific logs.
- **/var/log/cron.log**: Cron job logs.
- **/var/log/mail.log**: Email server logs.

### 📚 **Viewing Logs**

#### Using `cat` to View a Log File:
```bash
cat /var/log/syslog
```

This displays the contents of the `syslog` file.

#### Using `less` for Easy Navigation:
```bash
less /var/log/syslog
```

The `less` command allows you to scroll through the log file interactively.

#### Searching for Specific Entries in Logs:
You can use `grep` to search for specific strings in a log file. For example, to search for "error" messages:

```bash
grep "error" /var/log/syslog
```

---

## ⚙️ **5. Managing System Logs**

### 📚 **Log Rotation**

Over time, log files can grow large, consuming disk space. **Log rotation** is the process of automatically renaming and archiving old log files while creating new ones. This is managed by the `logrotate` utility.

#### Example Logrotate Configuration:
The logrotate configuration file is located at `/etc/logrotate.conf`, where you can define log rotation policies, such as how often logs should be rotated and how many old logs to keep.

### 📚 **Example: Logrotate for Apache Logs**
For example, to rotate Apache logs every week and keep 4 weeks of logs:

```bash
/var/log/apache2/*.log {
    weekly
    rotate 4
    compress
    delaycompress
    missingok
    notifempty
    create 0640 root adm
}
```

---

## 🧑‍💻 **6. Monitoring System Performance Over Time**

To keep an eye on your system’s performance, you might want to set up ongoing monitoring. Here are some common tools for long-term monitoring:

### 📚 **1. `sar` (System Activity Report)**

`sar` is a powerful tool for collecting and reporting system activity over time. It can show you data about CPU usage, memory, disk I/O, and more.

#### Example Usage:

```bash
sar -u 5 3
```

This will show CPU usage every 5 seconds, repeating 3 times.

---

### 📚 **2. `uptime`**

`uptime` shows how long the system has been running, along with load averages (average system load over the last 1, 5, and 15 minutes).

#### Example Usage:

```bash
uptime
```

Example output:

```bash
10:22:53 up 3 days, 12:34,  2 users,  load average: 0.08, 0.10, 0.08
```

---

## 💡 **7. Troubleshooting System Issues**

System monitoring and logs are essential when troubleshooting issues. Here are some tips for diagnosing common problems:

### 📚 **System Not Responding**

- **Check system load**: Use `top` or `htop` to check if any process is using excessive resources.
- **Disk space**: Use `df -h` to check if the disk is full.
- **System logs**: Check `/var/log/syslog` or `/var/log/dmesg` for any error messages.

### 📚 **Network Issues**

- **Check network interfaces**: Use `ifconfig` or `ip a` to check network interfaces.
- **Check routes**: Use `netstat -r` to check routing tables.
- **Ping tests**: Use `ping` to check the network connection.

