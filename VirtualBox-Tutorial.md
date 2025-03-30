# Virtualization with VirtualBox



## 🧑‍💻 **1. Introduction to Virtualization**

**Virtualization** is the creation of virtual (rather than physical) versions of resources such as servers, storage devices, and network resources. Virtualization allows you to run multiple virtual machines (VMs) on a single physical machine, making it possible to utilize resources more efficiently.

### 💻 **What is VirtualBox?**

**VirtualBox** is an open-source tool for running multiple operating systems on a single physical machine. It allows you to create and manage virtual machines (VMs), and each VM acts like an independent computer with its own operating system, applications, and configuration.

- **Free and Open Source**: VirtualBox is free to use and open-source, making it accessible to anyone.
- **Cross-Platform**: VirtualBox can run on various operating systems, such as Windows, macOS, Linux, and Solaris.
- **Easy to Use**: VirtualBox provides an easy-to-use graphical interface for creating and managing virtual machines.

---

## 🧑‍💻 **2. Why Use Virtualization?**

Here are some reasons why virtualization is widely used:

### 🧑‍💻 **Advantages of Virtualization**
- **Testing and Development**: Virtual machines allow you to test software in isolated environments without affecting your host system.
- **Resource Optimization**: Virtualization enables better utilization of hardware resources by running multiple operating systems on the same hardware.
- **Isolation**: Virtual machines provide isolation between different environments, reducing the risk of one application affecting others.
- **Snapshots and Rollbacks**: VirtualBox allows you to take snapshots of a virtual machine, so you can easily revert to a previous state if needed.

---

## 🧑‍💻 **3. Installing VirtualBox**

To start using VirtualBox, you need to install it on your system.

### 💻 **Installing VirtualBox on Linux**

1. **Install VirtualBox via Package Manager:**

   For **Ubuntu/Debian**, run the following commands:

   ```bash
   sudo apt update
   sudo apt install virtualbox
   ```

2. **Install VirtualBox via the official Oracle repository (optional):**

   If you want the latest version, you can download it directly from Oracle's website.

   ```bash
   sudo apt update
   sudo apt install virtualbox virtualbox-ext-pack
   ```

---

### 💻 **Installing VirtualBox on Windows/Mac**

1. **Download VirtualBox**:
   - Visit [VirtualBox's official website](https://www.virtualbox.org/).
   - Download the version for your operating system.

2. **Install the Software**:
   - Run the downloaded installer and follow the on-screen instructions.

---

## 🧑‍💻 **4. Creating a Virtual Machine**

Once VirtualBox is installed, you can create and manage virtual machines (VMs).

### 🧑‍💻 **Step-by-Step: Creating a Virtual Machine**

1. **Launch VirtualBox**:
   Open VirtualBox on your system. You should see the main interface with options to create, manage, and configure VMs.

2. **Click "New"**:
   In the VirtualBox window, click the “New” button to create a new virtual machine.

3. **Name and Type**:
   - **Name**: Give your virtual machine a descriptive name (e.g., "Ubuntu VM").
   - **Type**: Select the operating system type (e.g., Linux).
   - **Version**: Choose the specific version (e.g., Ubuntu 64-bit).

4. **Allocate Memory**:
   Choose how much RAM you want to assign to your virtual machine. A good starting point for most Linux systems is 2GB, but you can adjust this based on your system’s capabilities.

5. **Create a Virtual Hard Disk**:
   - **Disk Type**: Select "VDI" (VirtualBox Disk Image).
   - **Storage on Physical Hard Disk**: Choose whether to create a dynamically allocated or fixed-size disk. Dynamically allocated means the disk will grow in size as needed, whereas a fixed-size disk will reserve the full space from the start.
   - **Size**: Set the size of the virtual hard disk (e.g., 20GB).

6. **Finish**:
   Click "Create" to finish setting up the virtual machine.

---

## 🧑‍💻 **5. Installing an Operating System on the Virtual Machine**

Now that you’ve created a virtual machine, it’s time to install an operating system.

### 🧑‍💻 **Step-by-Step: Installing an OS**

1. **Select the Virtual Machine**:
   In the VirtualBox main window, click on the VM you created and click "Start."

2. **Choose the Installation Media**:
   - If you're installing from a **physical CD/DVD**, insert the disk into your drive.
   - If you're installing from an **ISO image** (e.g., an Ubuntu ISO), click the folder icon and select the ISO file.

3. **Start the VM**:
   After selecting the installation media, click "Start." The VM will boot up and begin the installation process of the operating system.

4. **Follow the OS Installation Steps**:
   The OS installation steps will be similar to installing on a physical machine. Follow the on-screen instructions to install the operating system.

---

## 🧑‍💻 **6. Managing Virtual Machines**

VirtualBox allows you to manage multiple virtual machines easily.

### 🧑‍💻 **Starting and Stopping Virtual Machines**

- **Start**: To start a VM, select it from the VirtualBox list and click "Start."
- **Pause**: To pause a VM, click on "Machine" in the menu and select "Pause."
- **Stop**: To stop a VM, click "Close" and choose "Power off the machine."

### 💻 **Changing VM Settings**

You can adjust the settings of a VM at any time:

1. **Select a VM** and click on "Settings."
2. **Adjust Settings** such as memory, CPU, hard disk, and network.

---

## 🧑‍💻 **7. VirtualBox Features**

### 🧑‍💻 **Snapshots**

Snapshots allow you to capture the state of a VM at any point in time. This is helpful for rolling back to a known working state.

1. **Take a Snapshot**:
   - Select the VM and click on "Snapshots" in the menu.
   - Click the camera icon to take a snapshot of the VM's current state.

2. **Revert to a Snapshot**:
   - Select the snapshot you want to revert to and click "Restore."

### 💻 **Shared Folders**

You can share files between the host system and the virtual machine using **shared folders**.

1. **Enable Shared Folders**:
   - In the VM’s settings, go to the "Shared Folders" tab.
   - Click the folder icon to add a folder on your host system that you want to share.

2. **Access Shared Folders in the VM**:
   - On a Linux VM, shared folders are typically mounted in the `/media/sf_<folder_name>` directory.

---

## 🧑‍💻 **8. VirtualBox Networking**

VirtualBox supports various networking modes to allow VMs to communicate with each other and with the outside world.

### 🧑‍💻 **Networking Modes**

- **NAT (Network Address Translation)**: The VM can access the internet through the host machine, but the host cannot access the VM.
- **Bridged Adapter**: The VM appears as a separate device on the network, making it accessible from other machines.
- **Host-Only Adapter**: The VM can only communicate with the host machine and other VMs on the same network.
- **Internal Network**: VMs can communicate only with each other within the same network.

