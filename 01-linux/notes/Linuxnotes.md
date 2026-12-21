# Notes

Add your notes here as you progress through this module.

## Template

When creating a new note, you can use this structure:

```markdown
# Linux

## Key Concepts

- sudo runs a permitted command as another user, usually root.
- the man page is the system's manual. Allowing the programmer to have a greater understanding of commands 
- >> apppend option preents the removal of text prevously stored in file
- To set zsh as the default shell, run the chsh -s /bin/zsh command. This may throwback an error so run sudo to override. After successsfully running the command line, if you run echo $SHELL, the shell may not be displaying the newly chaned default shell, i.e. /bin/bash . So restart terminal and run the echo command, you'll get /bin/zsh correctly as default shell
## Commands

ls - lists files
pwd - shows current directory
mkdir - create dirrectory/folder
rmdir - removes directory/folder
touch - create file
nano - open file
rm - removee file
echo - Display a line of text
cat - displays the contents of a file or combines multiple files.
grep - searches for specific words or patterns in files and displays the matching lines.
SHELL - User Interface that provides acce-ss to OS services (translates commands to actions) 
chsh - changes login shell
## Examples

(code examples)
 -
ali@WinTab:~/.coderco-dotfiles$ cd ..
ali@WinTab:~$ ls
Downloads  my-devops-learning
ali@WinTab:~$ mkdir Desktop
ali@WinTab:~$ ls
Desktop  Downloads  my-devops-learning
ali@WinTab:~$ cd Desktop
ali@WinTab:~/Desktop$ touch hello.txt
ali@WinTab:~/Desktop$ ls
hello.txt


ali@WinTab:~$ -ali@WinTab:~$ mkdir .secretfile
ali@WinTab:~$ ls -a
.       .bash_history  .coderco-dotfiles  .dotnet     .local       .terraform.d    Downloads
..      .bash_logout   .config            .gitconfig  .motd_shown  .vscode-server  my-devops-learning
.aws    .bashrc        .copilot           .landscape  .profile     .wget-hsts
.azure  .cache         .docker            .lesshst    .secretfile  .zshrc
ali@WinTab:~$

ali@WinTab:~$ touch file.txt
ali@WinTab:~$ echo "Hello World" > file.txt
ali@WinTab:~$ cat file.txt
Hello World
ali@WinTab:~$ echo "Second line test" >> file.txt
ali@WinTab:~$ grep "Hello" file.txt
Hello World
ali@WinTab:~$ grep "test" file.txt
Second line test
ali@WinTab:~$
## What I Learned

(your own summary)
```

## Your Notes


### Paths, files and manuals

- `cd /etc` uses an absolute path starting at the filesystem root. `cd Desktop` uses a path relative to the current directory.
- `ls -a` includes hidden files and directories whose names start with a dot.
- `cat` reads files. Use `ls` to list a directory.
- `>` creates or overwrites a file. `>>` appends to it.
- In `man grep`, type `/keyword` and press Enter to search the manual.

### Searching and filtering

- `grep -rins localhost /etc` searches subdirectories (`-r`), ignores case (`-i`), shows line numbers (`-n`) and hides errors for missing or unreadable files (`-s`).
- Flags can be grouped or written separately. Hiding errors leaves file permissions unchanged.

### Head, tail and pipes

- `head` shows the first 10 lines by default. `tail` shows the last 10.
- For both commands, `-n` sets the line count. With `tail -n +8`, reading starts at line 8 and continues to the end.
- A pipe (`|`) sends one command's output to the next command as input.

### Copying, moving and renaming

- `cp -r original backup` copies the directory and its contents into an existing `backup` directory as `backup/original`.
- `mv original/app.txt production` moves the file into the existing directory and keeps its name.
- `mv config.txt settings.txt` renames a file in the current directory.
- `mv original/logs.txt production/production.log` moves and renames the file in one step.

### Recursive operations

- Recursive means visiting every level of a directory tree. `cp -r` copies the tree and `rm -r` removes its contents before removing the directory itself.
- On the same filesystem, `mv` usually changes the directory name or location in one operation. Across filesystems it handles copying and removal automatically.
- Before removing the original, use `ls -R production.backup` to check the copied filenames and subdirectories. Plain `ls` in the parent only shows the backup directory name.

### Vim navigation

- Press `Esc` to enter Normal mode.
- Use `h` for left, `j` for down, `k` for up and `l` for right.
- `w` moves forward to a word start, `e` moves forward to a word end and `b` moves backward to a word start.
- From the `T` in `This is the`, press `w` to reach the `i` in `is`, then `e` to reach its `s`.
- `G` jumps to the last line of the file. `gg` jumps to the first line.
- `$` moves to the last character of the current line. `0` moves to the first column.
- `3j` moves down three lines and `7k` moves up seven. These movements depend on the starting line.
- `10G` jumps directly to line 10 and `2gg` jumps directly to line 2.

### Vim editing

- `i` inserts before the cursor and `a` appends after it. `I` starts at the first non-blank character and `A` appends at the end of the line.
- `o` opens a line below and `O` opens one above. Press `Esc` to return to Normal mode and use `:w` to save.
- `x` deletes the character under the cursor. From the start of `learning Linux`, `dw` removes `learning` and the following space.
- `dd` deletes the current line. Press `u` to undo the last change.
- `yy` copies (yanks) the current line. `2yy` copies it and the next line.
- After copying a whole line, `p` pastes below the current line and `P` pastes above it.
- `:q` quits when there are no unsaved changes. `:wq` saves and quits.
- `:q!` discards unsaved edits when closing the file in its only window. In the lab, this lets you undo the deletion of two lines by reopening the saved four-line file.

### Users and groups

- `id devtest1` shows the user ID (`uid`), primary group ID (`gid`) and all group memberships (`groups`).
- Each test account has its own primary group. Both belong to the supplementary group `users` (GID 100).
- `groups devtest1 devtest2` lists memberships for both accounts, one user per line. Compare with the earlier `id` output to check that existing groups are still present.
- `sudo gpasswd -d devtest1 devteam` removes one group membership while keeping the account.
- On Debian, `sudo deluser devtest1` normally keeps the home directory. `sudo deluser --remove-home devtest1` also deletes it. Keep the option together as one argument.
- `sudo groupdel devteam` deletes the group. Check with `getent group devteam`. Use `getent passwd devtest1` to check an account.
