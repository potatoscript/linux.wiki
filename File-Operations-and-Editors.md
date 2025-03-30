# 📚 **File Operations and Editors in Linux**



## 🌟 **1. Introduction to File Operations in Linux**

---

💡 **Files and Directories** are like **folders and documents** in Linux.  
✅ Files contain data (like a book). 📚  
✅ Directories contain files and other directories (like a bookshelf). 📂  

🎮 **Think of it like this:**  
- 📚 **File** – A page in your favorite storybook.  
- 📂 **Directory** – A folder where all your books are kept.  
- 🔍 **Navigation** – Moving between your books and folders.

---

## 🎯 **2. Basic File Operations**

---

### 📥 **1. Creating Files**

---

💡 Use the `touch` command to create an empty file.

```bash
touch [filename]
```

📚 **Examples:**
```bash
touch hello.txt
touch notes.txt
```

✅ **To Create Multiple Files:**
```bash
touch file1.txt file2.txt file3.txt
```

---

### 📂 **2. Creating Directories (Folders)**

---

💡 Use the `mkdir` command to create a new directory.

```bash
mkdir [directory_name]
```

📚 **Examples:**
```bash
mkdir my_folder
mkdir photos
```

✅ **To Create Multiple Directories:**
```bash
mkdir folder1 folder2 folder3
```

---

### 📝 **3. Viewing File Contents**

---

💡 Use the `cat` command to view file content.

```bash
cat [filename]
```

📚 **Examples:**
```bash
cat hello.txt
cat notes.txt
```

✅ **To View Large Files:**
```bash
less [filename]
```

---

### ✂️ **4. Copying Files and Directories**

---

💡 Use the `cp` command to copy files and directories.

```bash
# Copy a file
cp [source_file] [destination]
```

📚 **Examples:**
```bash
cp hello.txt backup.txt
cp notes.txt /home/user/documents/
```

✅ **Copy Directory:**
```bash
cp -r [source_directory] [destination]
```

---

### 🚚 **5. Moving (Renaming) Files and Directories**

---

💡 Use the `mv` command to move or rename files.

```bash
# Move a file
mv [source_file] [destination]
```

📚 **Examples:**
```bash
mv hello.txt /home/user/docs/
mv notes.txt backup_notes.txt   # Rename
```

✅ **Move Directory:**
```bash
mv folder1 /home/user/
```

---

### 🗑️ **6. Deleting Files and Directories**

---

💡 Use the `rm` command to remove files or directories.

```bash
# Delete a file
rm [filename]
```

📚 **Examples:**
```bash
rm hello.txt
rm notes.txt
```

✅ **To Remove a Directory:**
```bash
rm -r [directory_name]
```

✅ **To Force Delete:**
```bash
rm -rf [directory_name]
```

---

### 🔍 **7. Checking File Details**

---

💡 Use `ls` and `stat` commands to check file details.

```bash
# List files in directory
ls -l
```

📚 **Example:**
```bash
ls -l
```

✅ **To Get Detailed Information:**
```bash
stat [filename]
```

---

## 🚀 **3. Navigating Through Directories**

---

### 📂 **1. Changing Directory**

---

💡 Use the `cd` command to move between directories.

```bash
cd [directory_name]
```

📚 **Examples:**
```bash
cd my_folder
cd /home/user/docs
```

✅ **Go to Parent Directory:**
```bash
cd ..
```

✅ **Go to Home Directory:**
```bash
cd ~
```

---

### 🧭 **2. Listing Directory Contents**

---

💡 Use the `ls` command to list files in a directory.

```bash
ls [options] [directory_name]
```

📚 **Examples:**
```bash
ls
ls -l
ls -a
```

✅ **To List Hidden Files:**
```bash
ls -a
```

---

## 📝 **4. Introduction to Text Editors in Linux**

---

💡 **Text Editors** allow you to **edit text files** directly in the terminal.  
✅ Used for writing code, editing configurations, or creating notes.  

---

### 🎮 **Types of Text Editors:**
- 📝 **Nano** – Easy to use, beginner-friendly.  
- 📚 **Vim** – Advanced, powerful, and highly customizable.  
- ✏️ **Emacs** – Complex, but highly flexible.  

---

## ✏️ **5. Using Nano Text Editor**

---

### 📚 **1. Open a File in Nano**

---

```bash
nano [filename]
```

📚 **Examples:**
```bash
nano hello.txt
nano /etc/hostname
```

✅ **If the file does not exist, Nano creates it.**

---

### 📝 **2. Editing Text in Nano**

---

✅ **Move Cursor:** Use arrow keys ⬆️⬇️⬅️➡️  
✅ **Start Typing:** Just start typing to edit the file.  

---

### 💾 **3. Save and Exit in Nano**

---

✅ **To Save:**
- Press `CTRL + O` 📝  
- Press `Enter` to confirm.  

✅ **To Exit:**
- Press `CTRL + X` ❌  

✅ **To Exit Without Saving:**
- Press `CTRL + X`, then `N` 🚫  

---

## 🧠 **6. Using Vim Text Editor**

---

### 📚 **1. Open a File in Vim**

---

```bash
vim [filename]
```

📚 **Examples:**
```bash
vim hello.txt
vim /etc/hostname
```

✅ **Vim Modes:**
- ✏️ **Insert Mode:** To type and edit.  
- 🕹️ **Normal Mode:** To navigate and manipulate text.  
- 💾 **Command Mode:** To execute commands.

---

### ✨ **2. Basic Vim Commands**

---

✅ **Enter Insert Mode:** Press `i` ✏️  
✅ **Exit Insert Mode:** Press `ESC` 🚪  
✅ **Save File:**  
```bash
:w
```

✅ **Save and Exit:**
```bash
:wq
```

✅ **Exit Without Saving:**
```bash
:q!
```

---

### 🔄 **3. Move the Cursor in Vim**

---

✅ **Move Left:** `h` ⬅️  
✅ **Move Right:** `l` ➡️  
✅ **Move Up:** `k` ⬆️  
✅ **Move Down:** `j` ⬇️  

✅ **Go to Line Number:**
```bash
:[line_number]
```

---

## 🧑‍🎨 **7. Using Emacs Text Editor**

---

### 📚 **1. Open a File in Emacs**

---

```bash
emacs [filename]
```

📚 **Examples:**
```bash
emacs hello.txt
emacs /etc/hostname
```

✅ **Emacs Modes:**
- 📝 **Insert Mode:** Type and edit text.  
- 🕹️ **Command Mode:** Execute commands with `CTRL` or `ALT` keys.  

---

### 📝 **2. Basic Emacs Commands**

---

✅ **Save File:**
- `CTRL + X`, then `CTRL + S` 💾  

✅ **Exit File:**
- `CTRL + X`, then `CTRL + C` ❌  

✅ **Cut Text:**
- `CTRL + K` ✂️  

✅ **Paste Text:**
- `CTRL + Y` 📋  

✅ **Undo:**
- `CTRL + /` ⏪  

---

## 🛡️ **8. File Permission Basics**

---

💡 **File Permissions** define **who can do what** with a file.  

✅ **Three Types of Permissions:**
- 📚 **Read (`r`)** – View the file.  
- ✏️ **Write (`w`)** – Edit the file.  
- 🚀 **Execute (`x`)** – Run the file as a program.  

✅ **Three Types of Users:**
- 👤 **Owner** – The creator of the file.  
- 👥 **Group** – Users who share the file.  
- 🌎 **Others** – Everyone else.  

---

### 🎯 **1. Check File Permissions**

```bash
ls -l [filename]
```

📚 **Examples:**
```bash
ls -l hello.txt
```

✅ **Output:**
```
-rw-r--r-- 1 user user 1024 Mar 29 10:30 hello.txt
```

---

### 🔐 **2. Change File Permissions**

---

💡 Use `chmod` to change permissions.

```bash
chmod [permissions] [filename]
```

📚 **Examples:**
```bash
chmod 755 hello.sh
```

✅ **Common Permission Codes:**
- `7` – Read, Write, Execute (`rwx`)  
- `6` – Read, Write (`rw-`)  
- `5` – Read, Execute (`r-x`)  

✅ **Give Everyone Read, Write, Execute:**
```bash
chmod 777 file.txt
```

