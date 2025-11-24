# 5.3 🛠️ Managing File Permissions and Ownership (weight: 2)

**Weight:** 2  
**Description:** Understanding and manipulating file permissions and ownership settings on Linux.

---

## Key Knowledge Areas & Notes

### 🔐 File and Directory Permissions
- **Permissions** determine what users can do with files and directories.  
  - **r (read)**: View file contents / list directory contents  
  - **w (write)**: Modify file / add/remove files in directory  
  - **x (execute)**: Execute file / enter directory  
- **Permission structure**: `owner | group | others`  
  - Example: `-rwxr-xr--` → owner: rwx, group: r-x, others: r--  
- **Special permissions**:  
  - **setuid (s)**: Execute file as file owner  
  - **setgid (s)**: Execute file as group owner; new files inherit directory group  
  - **sticky bit (t)**: Only file owner can delete file in shared directory (e.g., `/tmp`)  

### 🆔 Ownership
- Each file and directory has:  
  - **Owner user**: Can modify permissions and contents  
  - **Owner group**: Group members with assigned permissions  
- Root user can override all permissions  
- Check ownership with `ls -l`  

### 🔢 Changing Permissions and Ownership
- **chmod**: Change permissions  
  - **Symbolic**: `chmod u+x file` → add execute for user  
  - `chmod g-w file` → remove write for group  
  - **Octal**: `chmod 755 file` → owner=rwx, group=rx, others=rx  
- **chown**: Change owner and group  
  - `sudo chown alice file` → change owner to alice  
  - `sudo chown alice:developers file` → change owner to alice and group to developers  

### 📂 Related Commands and Files
- **ls -l**: List files with detailed permissions, ownership, size, and timestamp  
- **ls -a**: Include hidden files (`.` and `..`)  
- **/etc/passwd**: Stores user account information (owner of files)  
- **/etc/group**: Stores group info (group ownership)  
- **chmod & chown**: Core utilities to manage permissions and ownership  
- Understand both **symbolic (u/g/o, +/-, r/w/x)** and **numeric (octal 0–7)** representations  

### 💡 Exam Tips
- Always check `ls -l` to confirm permissions and ownership.  
- Remember numerical permissions: r=4, w=2, x=1 → sum per category.  
- Understand differences between **user, group, others**, and special permissions (setuid, setgid, sticky).  
- Practice interpreting `ls -l` output to identify permission issues.
