# 🔒 **File and Directory Permissions in Linux**



## 🌟 **1. What are Linux File and Directory Permissions?**

---

💡 **Linux Permissions** control **who can access and modify files or folders**.  
✅ Protects important files from being accidentally modified.  
✅ Gives different levels of control to different users.  

🎮 **Think of it like this:**  
- 🔐 **File or Folder** – Like a room in your house.  
- 🔑 **Permissions** – The keys that allow you to enter or change things.  
- 🧍 **Users** – Different people with different levels of access.  

---

## 🎯 **2. Why are File Permissions Important?**

---

✅ **Security:** Prevents unauthorized access.  
✅ **Control:** Gives fine-grained control over files and folders.  
✅ **Privacy:** Keeps personal files safe from others.  

---

## 📚 **3. Understanding Linux Permission Basics**

---

### 🔢 **Permission Structure:**
```
-rwxr-xr--
```

✅ Each file has **10 characters** representing its permissions.  

---

### 📊 **Breakdown:**
```
rwxr-xr--
```

| Position | Permission | Meaning                  |
|----------|------------|--------------------------|
| 1        | `-`         | Type (`-` for file, `d` for directory) |
| 2-4      | `rwx`       | Owner’s permissions 🧑‍💻 |
| 5-7      | `r-x`       | Group permissions 👥 |
| 8-10     | `r--`       | Others' permissions 🌎 |
 
---

### 🛠️ **Permission Types:**
| Symbol | Meaning            | Numeric Value |
|--------|-------------------|----------------|
| `r`    | Read 📚           | 4 |
| `w`    | Write ✏️           | 2 |
| `x`    | Execute 🚀        | 1 |
| `-`    | No permission ❌   | 0 |

---

## 🚀 **4. Checking File and Directory Permissions**

---

💡 Use the **`ls -l`** command to view file permissions.

```bash
ls -l
```

📚 **Example:**
```bash
-rwxr--r-- 1 lucy users 4096 Mar 29 10:00 notes.txt
```

---

### 📊 **Breakdown of Example:**
```
-rwxr--r--
```

✅ **`-`** – Regular file (not a directory).  
✅ **`rwx`** – Owner can **read, write, and execute**.  
✅ **`r--`** – Group can only **read**.  
✅ **`r--`** – Others can only **read**.  

---

## 🕹️ **5. How to Change Permissions with chmod**

---

### 🎯 **Syntax:**
```bash
chmod [options] [permissions] [file_name]
```

✅ **chmod** – Change file permissions.  
✅ **options** – Special modifiers (optional).  
✅ **permissions** – The new permission settings.  
✅ **file_name** – The file or folder to modify.

---

### 📚 **Examples:**
```bash
chmod 755 script.sh
```
✅ Owner: **rwx** (7)  
✅ Group: **r-x** (5)  
✅ Others: **r-x** (5)  

---

## 📊 **6. Numeric Permission Values**

---

💡 **Numeric Mode** uses numbers to set permissions.

| Permission | Symbol | Binary | Decimal |
|------------|--------|--------|---------|
| None       | `---`  | 000    | 0 |
| Execute    | `--x`  | 001    | 1 |
| Write      | `-w-`  | 010    | 2 |
| Read       | `r--`  | 100    | 4 |
| Read & Write | `rw-` | 110    | 6 |
| Read, Write & Execute | `rwx` | 111 | 7 |

---

### 🎮 **How to Calculate Permissions:**

✅ **Owner (User):** Read, write, execute = **7**  
✅ **Group:** Read and execute = **5**  
✅ **Others:** Read and execute = **5**  

```bash
chmod 755 my_script.sh
```

📚 **Examples:**
- `700` – Only the owner can do anything.  
- `755` – Owner can modify, others can only read/execute.  
- `644` – Owner can write, others can only read.  

---

## 🛠️ **7. Changing Permissions with Symbolic Mode**

---

💡 Use **symbolic mode** to change individual permissions.

### 🎯 **Syntax:**
```bash
chmod [user/group/others] [operation] [permission] [file_name]
```

✅ `u` – User (owner) 👤  
✅ `g` – Group 👥  
✅ `o` – Others 🌎  
✅ `a` – All (user, group, others)  

---

### 🔥 **Operations:**
| Symbol | Meaning               |
|--------|----------------------|
| `+`    | Add a permission      |
| `-`    | Remove a permission   |
| `=`    | Set exact permission  |

---

### 📚 **Examples:**
```bash
chmod u+x script.sh   # Add execute for owner 🚀
chmod g-w file.txt    # Remove write for group ❌
chmod o=r file.txt    # Set others to read only 📚
```

---

## 🔥 **8. How to Change Ownership with chown**

---

💡 **chown (change owner)** changes file ownership.  

### 🎯 **Syntax:**
```bash
chown [user:group] [file_name]
```

✅ **user** – New file owner 👤  
✅ **group** – New group 👥  
✅ **file_name** – File or folder to modify 📂  

---

### 📚 **Examples:**
```bash
chown lucy:users file.txt  # Change owner to Lucy 👩‍💻
chown root:root config.conf  # Change owner to root 👑
```

✅ To change only the group:
```bash
chown :admins file.txt
```

✅ To change ownership of a folder and all its contents:
```bash
chown -R lucy:users /home/lucy/projects
```

---

## 📂 **9. How to Change Group with chgrp**

---

💡 **chgrp (change group)** modifies group ownership.  

### 🎯 **Syntax:**
```bash
chgrp [group_name] [file_name]
```

✅ **group_name** – New group 👥  
✅ **file_name** – File or folder 📂  

---

### 📚 **Examples:**
```bash
chgrp users file.txt  # Change group to users 👥
chgrp -R staff /projects  # Change group for all files in a folder 📚
```

---

## 🕹️ **10. Special Permissions (Advanced)**

---

### 📝 **1. SUID (Set User ID)**
✅ Allows a file to be run as the owner.  

```bash
chmod u+s file
```

✅ Run as the file’s owner, not the user running it.  

---

### 📝 **2. SGID (Set Group ID)**
✅ Run as the group that owns the file.  

```bash
chmod g+s file
```

✅ Applies group permissions automatically.  

---

### 📝 **3. Sticky Bit**
✅ Prevents file deletion by anyone except the owner.  

```bash
chmod +t /folder
```

✅ Useful for shared directories like `/tmp`.

