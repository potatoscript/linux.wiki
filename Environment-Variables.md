# Environment Variables and PATH in Linux



## 🧑‍💻 **1. Introduction to Environment Variables**

**Environment variables** are key-value pairs that store information about the system environment. These variables are used by the shell and other programs to determine system configuration and set preferences. They can define paths, configurations, and other important system settings.

### 🔍 **What are Environment Variables?**
Environment variables can control various aspects of the system, such as:
- **User settings**: The user's home directory, shell preferences, etc.
- **System configuration**: Path to important system files, configurations for software, etc.

### 🧑‍💻 **Common Environment Variables**:
- **$HOME**: Represents the home directory of the user.
- **$USER**: The current logged-in username.
- **$SHELL**: The current shell being used.
- **$PATH**: A list of directories where the shell looks for executable files.

---

## 🛠️ **2. Setting and Viewing Environment Variables**

### 🧑‍💻 **Viewing Environment Variables**:
To see all the environment variables, you can use the `printenv` command:

```bash
printenv
```

You can also use the `echo` command to display the value of a specific variable:

```bash
echo $HOME
```

---

## 📝 **3. Setting Environment Variables**

You can set environment variables temporarily in your current session or permanently for future sessions.

### 🧑‍💻 **Temporarily Setting Environment Variables**:
To set an environment variable for the current session, simply use the `export` command:

```bash
export VARIABLE_NAME="value"
```

Example:

```bash
export MY_VARIABLE="Hello, World!"
```

To check if the variable is set, use `echo`:

```bash
echo $MY_VARIABLE
```

This will output:

```bash
Hello, World!
```

**Note**: This variable will only exist in the current terminal session. Once you close the terminal, the variable will no longer be available.

### 🧑‍💻 **Permanently Setting Environment Variables**:
To make the variable persist across sessions, you can add it to one of the following files, depending on the shell you use:
- For **Bash**, add it to `~/.bashrc` (for the current user) or `/etc/bash.bashrc` (for all users).
- For **Zsh**, add it to `~/.zshrc`.

Example (add this to `~/.bashrc`):

```bash
export MY_VARIABLE="Persistent Value"
```

After saving the file, reload it with:

```bash
source ~/.bashrc
```

Now, the variable will be available every time you open a new terminal.

---

## ⚙️ **4. Understanding the PATH Environment Variable**

### 🧑‍💻 **What is $PATH?**
The `$PATH` environment variable is a critical part of Linux. It stores a list of directories separated by colons (`:`), and it tells the shell where to look for executable files when you run a command.

For example, if you run the `ls` command, the shell checks the directories listed in `$PATH` to find the `ls` program and then executes it.

### 🧑‍💻 **Viewing $PATH**:
To see the current value of `$PATH`, use:

```bash
echo $PATH
```

The output will look something like this:

```bash
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```

These are the directories the system checks when you run a command. The order is important. For instance, if two directories contain the same executable, the shell will run the one that appears first in the `$PATH`.

---

## 🔄 **5. Modifying the $PATH Variable**

### 🧑‍💻 **Adding a New Directory to $PATH**:
If you have a custom directory with scripts or executables you want to be able to run from anywhere, you can add it to your `$PATH`.

1. Open your terminal and edit the `~/.bashrc` file (or `~/.zshrc` for Zsh users):

   ```bash
   nano ~/.bashrc
   ```

2. Add a line at the end of the file to append your directory to `$PATH`. For example, if you have a directory called `/home/username/mybin`, you would add:

   ```bash
   export PATH=$PATH:/home/username/mybin
   ```

3. Save the file and reload the shell configuration:

   ```bash
   source ~/.bashrc
   ```

4. Verify the new directory has been added to `$PATH`:

   ```bash
   echo $PATH
   ```

Now, any executable file inside `/home/username/mybin` can be run from anywhere in the terminal.

---

## 🧑‍💻 **6. Common Uses of Environment Variables**

- **$HOME**: Refers to the user's home directory, often used in scripts to store user-specific files.
  
  Example:

  ```bash
  cd $HOME/Documents
  ```

- **$USER**: Holds the name of the currently logged-in user. This is useful in scripts that need to refer to the user.

  Example:

  ```bash
  echo "Welcome, $USER!"
  ```

- **$SHELL**: Tells you which shell is currently being used. This can help determine if you're using Bash, Zsh, or another shell.

  Example:

  ```bash
  echo "You are using $SHELL"
  ```

- **$EDITOR**: Specifies the default text editor. For example, if you prefer using `nano` as your editor, you can set:

  ```bash
  export EDITOR=nano
  ```

---

## 🧑‍💻 **7. Clearing Environment Variables**

If you no longer need an environment variable, you can unset it using the `unset` command:

```bash
unset MY_VARIABLE
```

After using this command, `MY_VARIABLE` will no longer be available in the current session.

