# Linux Commands Learning

## Basic commands I learned:


In Linux, navigation commands are commands used to move around the file system (folders).

1. Navigation Commands

	- pwd → shows current directory (where you are)
	- ls  → lists files and folders in current directory
	- cd folder_name → go into a folder
	- cd .. → go one level up (parent directory)
	- cd  → go to root directory
	- cd ~  → go to home directory
	- cd -  → go back to previous directory you were in
	- ls -a → shows all files, including hidden ones (starting with)
	- ls -i → shows files with their inode numbers (unique file IDs)
	- ls -l → shows files in long format (permissions, owner, size, date, etc.)



2. File & Directory Management

	- touch file → create empty file
	- mkdir folder → create folder
	- mkdir -p → creates a folder and parent folders if they don’t exist.
	- rm file → delete file
	- rm -r folder → delete folder (with contents)
	- cp file1 file2 → copy file
	- mv file1 file2 → move/rename file
	- rmdir folder → delete empty folder
	- cat file → show file content
	- nano file → edit file in terminal



3. Viewing File Content

	- cat file → show full file content
	- cat -n → shows file content with line numbers.
	- less file → view file page by page
	- more file → view file page by page (simple)
	- head file → show first 10 lines
	- tail file → show last 10 lines
	- tail -f file → live view (updates as file changes)



4. Searching & Filtering

	- grep "text" file → search text in file
	- grep -i "text" file → ignore case
	- grep -r "text" folder → search in all files in folder
	- grep -n → shows matching lines with line numbers
	- grep -v → shows lines that do NOT match the pattern
	- find /path -name "file" → find file by name
	- locate file → quickly find file (database search)
	- sort file → sort lines
	- uniq file → remove duplicate lines
	- awk → process text by columns
	- sed → edit/replace text in files



5. Text Processing

	- wc → count lines, words, characters
	- wc -l → count lines
	- wc -w → count words
	- sort → sort lines alphabetically
	- sort -n → sort numbers (numeric order)
	- sort -nr → sort numbers in reverse (big → small)
	- tr → replace or delete characters



6. Links

	- ln → create a hard link (same file data, different name)
	- ln -s → create a symbolic link (shortcut)

Concepts:

	Hard link → another name for the same file (same inode, same data)
	Symbolic link → shortcut to a file/folder (points to path, can break if original is deleted)



7. Redirection & Pipes (Very Important)

	- > → redirect output to a file (overwrite)
	- >> → redirect output to a file (append)
	- | → pipe output of one command to another

Examples:

	ls > file.txt → save output of ls into file
	cat file.txt | grep test → send file content to grep and filter lines with “test”


8. Script Execution

	- bash script.sh → run script using Bash
	- sh script.sh → run script using shell
	- ./script.sh → run script directly (if executable)
	- chmod +x script.sh → make script executable


9. User Management

	- useradd → create a new user
	- useradd -m → create user + home directory
	- passwd  → set/change password
	- userdel → delete user
	- userdel -r → delete user + home directory
	- usermod → modify user (name, groups, shell, etc.)
	- sudo command → run command as admin (root)


10. Group Management

	- groupadd name → create a new group
	- groupdel name → delete a group
	- groupmod → modify a group
	- usermod -aG group user → add user to a group
	- groups → show user’s groups
	- id user → show user + group IDs



11. Ownership & Permissions

	- chmod → change file permissions (read/write/execute)
	- chown → change file owner
	- chgrp → change file group

rwx → permissions

 	- r = read
 	- w = write
 	- x = execute

Symbolic mode → uses letters

  	Example: chmod u+rwx file (user gets full access)

Numeric mode → uses numbers

  	r = 4, w = 2, x = 1
Examples:

   	- 777 → full access for everyone
  	- 764 → owner full, group read+write, others read
  	- 700 → only owner full access


12. User Information Commands

	- who → shows logged-in users
	- whoami → shows current user
	- id → shows user ID and groups
	- w → shows users and what they are doing
	- last → shows login history
	- finger user → shows user info (if installed)


13. Important Linux System Files

	- /etc/passwd → user accounts info
	- /etc/shadow → encrypted passwords
	- /etc/group → group info
	- /etc/sudoers → sudo permissions
	- /etc/hostname → system name
	- /etc/hosts → local DNS mapping
	- /etc/fstab → disk mounting info









