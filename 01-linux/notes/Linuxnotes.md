# Notes

Add your notes here as you progress through this module.

## Template

When creating a new note, you can use this structure:

```markdown
# Linux

## Key Concepts

- sudo bypasses permission denials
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

- [ ] Add your first note

