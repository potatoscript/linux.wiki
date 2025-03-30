# 👥 **Users and Groups Management in Linux**


## 🌟 **1. What are Users and Groups in Linux?**

---

💡 **Users and Groups** control **who can access what** in the system.  
✅ Users = Individual accounts 👤  
✅ Groups = Collections of users 👥  

🎮 **Think of it like this:**  
- 👤 **User** – A player in a game.  
- 👥 **Group** – A team of players with the same abilities.  
- 🔐 **Permissions** – Rules to control what they can do.

---

## 🎯 **2. Why Do We Need Users and Groups?**

---

✅ **Security:** Restrict unauthorized access.  
✅ **Collaboration:** Share resources securely.  
✅ **Flexibility:** Assign different permissions to different users.  

---

## 📚 **3. Understanding User Types in Linux**

---

### 👤 **1. Root User (Superuser)**

✅ **Root User** has **full control** over the system.  
✅ Can modify any file, change settings, and install software.  

```bash
sudo su
```

✅ **Be Careful:** Root access can break the system if misused! ⚠️

---

### 👩‍💻 **2. Regular Users**

✅ Regular users have limited permissions.  
✅ They can only modify their own files.  

```bash
whoami
```

✅ **Example:**
```
lucy
```

---

### 🧑‍🤝‍🧑 **3. System Users**

✅ Created by the system to run services.  
✅ Cannot log in directly.  

```bash
cat /etc/passwd
```

---

## 🚀 **4. How to Create and Manage Users**

---

### 📝 **1. Create a New User**

---

💡 Use the `adduser` or `useradd` command to create a new user.

```bash
# Create a new user
sudo adduser [username]
```

📚 **Examples:**
```bash
sudo adduser lucy
```

✅ **Pro Tip:**  
- `adduser` – Easier, interactive command.  
- `useradd` – Basic, requires extra options.

---

### 🔐 **2. Set or Change User Password**

---

💡 Use the `passwd` command to set or change a user’s password.

```bash
sudo passwd [username]
```

📚 **Examples:**
```bash
sudo passwd lucy
```

✅ Enter and confirm the new password.

---

### 🚪 **3. Delete a User**

---

💡 Use the `deluser` or `userdel` command to remove a user.

```bash
# Delete a user
sudo deluser [username]
```

📚 **Examples:**
```bash
sudo deluser lucy
```

✅ **To remove the user and their home directory:**
```bash
sudo deluser --remove-home lucy
```

---

### 🔁 **4. Modify a User**

---

💡 Use the `usermod` command to modify user details.

```bash
sudo usermod [options] [username]
```

✅ **Options:**
- `-l` – Change login name  
- `-d` – Change home directory  
- `-G` – Add user to a group  

📚 **Examples:**
```bash
sudo usermod -l lucyb new_lucy   # Change username
sudo usermod -d /home/new_home lucy   # Change home directory
```

---

## 👥 **5. Group Management in Linux**

---

### 🎯 **1. What are Groups?**

---

💡 **Groups** allow multiple users to share files and permissions.  

✅ **Primary Group:** Assigned when a user is created.  
✅ **Supplementary Group:** Additional groups for shared access.  

---

### 📝 **2. Create a New Group**

---

💡 Use the `groupadd` command to create a group.

```bash
sudo groupadd [groupname]
```

📚 **Examples:**
```bash
sudo groupadd developers
```

---

### 🚪 **3. Delete a Group**

---

💡 Use the `groupdel` command to remove a group.

```bash
sudo groupdel [groupname]
```

📚 **Examples:**
```bash
sudo groupdel developers
```

---

### 🔁 **4. Modify a Group**

---

💡 Use the `groupmod` command to change a group’s name.

```bash
sudo groupmod -n [new_groupname] [old_groupname]
```

📚 **Examples:**
```bash
sudo groupmod -n devs developers
```

---

## 🧑‍🤝‍🧑 **6. Adding Users to Groups**

---

### 🎯 **1. Add a User to a Group**

---

💡 Use the `usermod` command to add a user to a group.

```bash
sudo usermod -aG [groupname] [username]
```

📚 **Examples:**
```bash
sudo usermod -aG developers lucy
```

✅ **To Add Multiple Groups:**
```bash
sudo usermod -aG group1,group2 lucy
```

---

### 🔍 **2. Check User Groups**

---

💡 Use the `groups` or `id` command to check which groups a user belongs to.

```bash
groups [username]
```

📚 **Examples:**
```bash
groups lucy
```

✅ **Using `id`:**
```bash
id lucy
```

---

### ❌ **3. Remove a User from a Group**

---

💡 Use the `gpasswd` command to remove a user from a group.

```bash
sudo gpasswd -d [username] [groupname]
```

📚 **Examples:**
```bash
sudo gpasswd -d lucy developers
```

---

## 🔐 **7. Changing User and Group Ownership**

---

### 🎯 **1. Change File Ownership**

---

💡 Use the `chown` command to change the file owner.

```bash
sudo chown [user:group] [file_name]
```

📚 **Examples:**
```bash
sudo chown lucy:developers notes.txt
```

---

### 📂 **2. Change Group Ownership**

---

💡 Use the `chgrp` command to change group ownership.

```bash
sudo chgrp [group_name] [file_name]
```

📚 **Examples:**
```bash
sudo chgrp developers notes.txt
```

---

## 🛡️ **8. Managing sudo Access**

---

### 🎯 **1. Add User to sudo Group**

---

💡 Add a user to the **sudo** group to give them administrative privileges.

```bash
sudo usermod -aG sudo [username]
```

📚 **Examples:**
```bash
sudo usermod -aG sudo lucy
```

✅ **Check sudo Access:**
```bash
sudo -l
```

---

### ❌ **2. Remove sudo Access**

---

💡 Remove a user from the sudo group to revoke privileges.

```bash
sudo deluser [username] sudo
```

📚 **Examples:**
```bash
sudo deluser lucy sudo
```

---

## 🕹️ **9. Switching Between Users**

---

💡 Use the `su` command to switch between users.

```bash
su [username]
```

📚 **Examples:**
```bash
su lucy
```

✅ **To Switch Back:**
```bash
exit
```

✅ **To Switch as Root:**
```bash
sudo su
```

---
