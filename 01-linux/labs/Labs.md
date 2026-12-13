# Lab 01: Linux File and Directory Searching

## Objective

Learn how to navigate Linux directories, locate files, search file contents and use grep flags to filter search results.

## Commands Used

- `cd /etc` - Navigate to the /etc directory.
- `ls` - List files and directories.
- `cat /etc` - Attempt to display directory contents.
- `man cat` - View the cat command manual.
- `man grep` - View the grep command manual.
- `grep root /etc/passwd` - Search for lines containing root.
- `grep -n root /etc/passwd` - Display matching lines with line numbers.
- `grep -ri localhost /etc` - Search recursively, ignoring case.
- `sudo grep -ri localhost /etc` - Search with elevated privileges.
- `grep -ris localhost /etc` - Search recursively and suppress error messages.
- `grep -rins localhost /etc` - Search recursively, ignore case, display line numbers and suppress errors.

## Output

### Exercise 1 - Locate a file

- Successfully located the passwd file within /etc using cd and ls.

### Exercise 2 - Search file contents

Command:

```bash
grep -n root /etc/passwd
```

Output:

```text
1:root:x:0:0:root:/root:/bin/bash
```

- Successfully located the matching line and its line number.

### Exercise 3 - Recursive searching

Command:

```bash
sudo grep -ri localhost /etc
```

- Successfully searched files and subdirectories within /etc.
- Ignored uppercase and lowercase differences.
- Resolved permission errors using sudo.

### Exercise 4 - Advanced filtering

Command:

```bash
grep -rins localhost /etc
```

Sample output:

```text
/etc/systemd/resolved.conf:38:#CacheFromLocalhost=no
/etc/hosts:4:127.0.0.1 localhost
/etc/hosts:8:::1 ip6-localhost ip6-loopback
```

- Successfully displayed filenames, matching lines and line numbers.
- Suppressed permission errors without using sudo.

## Challenges

- Attempted to use cat on a directory and received an "Is a directory" error. Resolved this by using ls instead.
- Encountered permission denied errors during recursive searching. Initially resolved this using sudo.
- Attempted to use the incorrect flag --binary-files=TYPE.
- Used man grep to discover the correct -s flag to suppress error messages.
- Learned how to combine multiple flags into a single command.

## What I Learned

- The difference between files and directories.
- How to navigate the Linux filesystem.
- How to search file contents using grep.
- How to search through multiple directories recursively.
- How to use manual pages to discover commands and flags independently.
- How Linux file permissions affect search results.
- Suppressing permission errors does not grant access to restricted files.
- Multiple grep flags can be combined or written separately.

## Key Flags

- `-r` - Recursive searching.
- `-i` - Ignore case sensitivity.
- `-n` - Display line numbers.
- `-s` - Suppress error messages.

## Completed Labs

- [x] Exercise 1 - Locate a file.
- [x] Exercise 2 - Search file contents.
- [x] Exercise 3 - Recursive searching.
- [x] Exercise 4 - Advanced filtering.
- [ ] Exercise 5 - Display matching filenames only.

## Result

- Completed exercises: 4/4 attempted.
- Status: Passed.
