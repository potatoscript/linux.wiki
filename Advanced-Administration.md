# Advanced Linux Administration



## 🧑‍💻 **1. Introduction to Advanced Linux Administration**

Advanced Linux Administration is a deeper dive into the core systems, services, and performance optimization of Linux. This section focuses on mastering the art of managing servers, configuring complex networks, fine-tuning system performance, and automating tasks with advanced tools.

---

## 🧑‍💻 **2. Kernel Tuning and Optimization**

### 🧑‍💻 **Understanding the Kernel**

The Linux kernel is the heart of the system. It's essential for handling hardware, system resources, and communication between software and hardware.

- **Kernel Parameters**: Linux allows you to modify kernel parameters to optimize the system's performance or behavior.
- **Sysctl**: The `sysctl` command allows you to view or change kernel parameters.

Example: View all kernel parameters

```bash
sysctl -a
```

Example: Change the maximum number of open files:

```bash
sudo sysctl -w fs.file-max=100000
```

- **Persistent Kernel Parameters**: To make changes persistent across reboots, edit the `/etc/sysctl.conf` file or add custom configurations to `/etc/sysctl.d/`.

---

## 🧑‍💻 **3. System Performance Tuning**

Optimizing your Linux system’s performance is crucial, especially in production environments. You can tune performance by adjusting resource allocation, optimizing disk I/O, and configuring memory settings.

### 🧑‍💻 **CPU Performance**

1. **`top` and `htop`**: Use `top` or `htop` to monitor CPU usage.

   ```bash
   top
   ```

2. **CPU Frequency Scaling**: Linux allows you to change CPU frequency scaling to manage power consumption and system performance.

   Example: Check the current CPU frequency scaling governor:

   ```bash
   cpupower frequency-info
   ```

3. **`nice` and `renice`**: Adjust the priority of running processes using `nice` (for starting new processes) and `renice` (for modifying the priority of running processes).

   Example: Run a process with lower priority:

   ```bash
   nice -n 10 command
   ```

### 🧑‍💻 **Memory Optimization**

1. **`free` and `vmstat`**: Check memory usage with `free` or `vmstat`.

   ```bash
   free -h
   vmstat 1
   ```

2. **Swapping and Paging**: Linux uses swap space when physical memory is exhausted. Adjust swap space settings for better memory management.

   Example: Disable swapping (be cautious):

   ```bash
   sudo swapoff -a
   ```

   To make it permanent, edit `/etc/fstab` and remove swap entries.

---

## 🧑‍💻 **4. Advanced Networking and Firewall Configuration**

Linux offers powerful networking tools for administrators. You can configure advanced networking features, including custom routing, VPNs, and firewall settings.

### 🧑‍💻 **Advanced Networking**

1. **Network Interfaces**: You can configure static IP addresses and set up advanced network configurations through files such as `/etc/network/interfaces` (for older systems) or `/etc/netplan/*.yaml` (for modern systems using Netplan).

   Example: Configuring a static IP address (Netplan):

   ```yaml
   network:
     version: 2
     renderer: networkd
     ethernets:
       eth0:
         dhcp4: false
         addresses:
           - 192.168.1.10/24
         gateway4: 192.168.1.1
         nameservers:
           addresses:
             - 8.8.8.8
             - 8.8.4.4
   ```

2. **Network Diagnostics**: Linux provides several tools to troubleshoot network issues:
   - `ping`: Test connectivity.
   - `traceroute`: Trace the path of packets.
   - `netstat` and `ss`: View active connections.
   - `ifconfig` and `ip`: Configure and view network interfaces.

### 🧑‍💻 **Firewall Configuration**

1. **`iptables` and `nftables`**: These are the two primary tools for managing firewall rules. `iptables` is still widely used, but `nftables` is newer and more powerful.

   Example: Block incoming SSH traffic using `iptables`:

   ```bash
   sudo iptables -A INPUT -p tcp --dport 22 -j DROP
   ```

2. **`ufw` (Uncomplicated Firewall)**: `ufw` is a front-end for `iptables` that simplifies managing firewall rules.

   Example: Allow SSH traffic:

   ```bash
   sudo ufw allow ssh
   sudo ufw enable
   ```

---

## 🧑‍💻 **5. Advanced Disk Management**

Efficient disk management is crucial for managing large volumes of data. Linux provides several tools to partition, format, and monitor disk usage.

### 🧑‍💻 **LVM (Logical Volume Management)**

LVM allows for flexible disk management by creating logical volumes, which can be resized dynamically without rebooting.

1. **Create a Physical Volume (PV)**:

   ```bash
   sudo pvcreate /dev/sdb
   ```

2. **Create a Volume Group (VG)**:

   ```bash
   sudo vgcreate vg_data /dev/sdb
   ```

3. **Create a Logical Volume (LV)**:

   ```bash
   sudo lvcreate -L 10G -n lv_data vg_data
   ```

4. **Format the Logical Volume**:

   ```bash
   sudo mkfs.ext4 /dev/vg_data/lv_data
   ```

### 🧑‍💻 **RAID Configuration**

RAID (Redundant Array of Independent Disks) provides redundancy and performance improvements by combining multiple physical disks.

1. **Create RAID Arrays**: You can configure RAID using `mdadm`.

   Example: Create a RAID 1 (mirroring) array:

   ```bash
   sudo mdadm --create /dev/md0 --raid-devices=2 --level=1 /dev/sdb /dev/sdc
   ```

---

## 🧑‍💻 **6. High Availability and Load Balancing**

Linux offers solutions for creating highly available systems and distributing workloads across multiple servers.

### 🧑‍💻 **HAProxy**

`HAProxy` is a popular load balancer and proxy server used to distribute traffic between multiple servers.

1. **Install HAProxy**:

   ```bash
   sudo apt install haproxy
   ```

2. **Configure HAProxy**: Edit `/etc/haproxy/haproxy.cfg` to define load balancing rules.

   Example configuration:

   ```cfg
   frontend http_front
     bind *:80
     default_backend http_back

   backend http_back
     balance roundrobin
     server web1 192.168.1.10:80 check
     server web2 192.168.1.11:80 check
   ```

3. **Start HAProxy**:

   ```bash
   sudo systemctl restart haproxy
   ```

---

## 🧑‍💻 **7. Virtualization with KVM**

Linux supports virtualization with KVM (Kernel-based Virtual Machine), enabling you to run virtual machines (VMs) on your server.

1. **Install KVM and Virtualization Tools**:

   ```bash
   sudo apt install qemu-kvm libvirt-bin virt-manager
   ```

2. **Create a Virtual Machine**: Use `virt-manager` or the `virsh` command line tool to create and manage virtual machines.

   Example: Create a VM with `virt-manager` GUI:

   ```bash
   virt-manager
   ```

---

## 🧑‍💻 **8. System Automation with Ansible**

Ansible is an automation tool that allows you to automate repetitive tasks like configuring servers, deploying applications, and running updates.

1. **Install Ansible**:

   ```bash
   sudo apt install ansible
   ```

2. **Create Playbooks**: Write playbooks to automate server configuration tasks.

   Example: Create a playbook to install and configure NGINX:

   ```yaml
   ---
   - name: Install NGINX
     hosts: webservers
     become: yes
     tasks:
       - name: Install nginx
         apt:
           name: nginx
           state: present

       - name: Start nginx
         service:
           name: nginx
           state: started
           enabled: yes
   ```

3. **Run Playbooks**:

   ```bash
   ansible-playbook install_nginx.yml
   ```

