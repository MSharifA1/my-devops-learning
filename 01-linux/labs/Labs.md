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

# Lab 02: Head, Tail and Pipes

## Objective

Select lines from a 15-line file using line counts and pipes.

## Commands Used

- `head -n 5 multiline.txt` - Display the first five lines.
- `tail -n 3 multiline.txt` - Display the last three lines.
- `tail -n 8 multiline.txt` - Display the last eight lines.
- `head -n 10 multiline.txt | tail -n 5` - Display lines 6–10.
- `tail -n +8 multiline.txt` - Display lines 8–15.

## Challenges

- Giving `tail` the filename again after a pipe makes it read the original file. Leaving out the filename lets it read the output from `head`.

## Result

- Completed exercises: 5/5 attempted.
- Status: Passed.
- [ ] Exercise 6 - Use two pipes to filter lines 5–12 for lowercase `v`.

# Lab 03: Copying, Moving and Removing Files

## Result

- Exercise 1 - Copying files (3/4). Verified all three files inside `backup/original`. Initially created both directories outside `linux-practise`.
- [x] Exercise 2 - Moving and renaming (4/4). Verified `production` contains `app.txt` and `production.log`, and `original` contains only `settings.txt`.
- [x] Exercise 3 - Recursive copying and removal (4/4). Created `archive/old.log`, copied with `cp -r production production.backup` and ran `rm -r production`. After deletion, `ls -R production.backup` confirmed `app.txt`, `production.log` and `archive/old.log`. Next time, check before deleting.
- Total score - 11/12.

## Challenges

- Tried using `>` with a directory. Changed into `original` before using `touch` to create the files.
- Returned to the parent directory so the source path resolved, then added `-r` to copy the directory.
- Renamed the wrong file and reversed the change with `mv settings.txt logs.txt`. Corrected `configs.txt` to `config.txt` after checking the listing.

# Lab 04: Vim Navigation

## Result

- [ ] Exercise 1 - Basic movement (3/4). Reached line 4 on `n` (column 3). Target is `i` (column 2).
- [x] Exercise 2 - Word navigation (4/4). From `This`, used `w e w b b` to reach `i` in `is`, then `s`, then `t` in `the`, then back through `is` to `T` in `This`.
- [x] Exercise 3 - Line navigation (4/4). Used `G`, `$`, `0` and `gg` in order.
- [x] Exercise 4 - Efficient navigation (4/4). Used `10G`, `3j`, `7k` and `2gg`. Confirmed that `10G` reached line 10 on retry.
- Total score - 15/16.

# Lab 05: Vim Editing

## Progress in devops.txt

- Exercise 1 - Inserting and appending (4/4, self-reported). Added text at both ends of the first line and opened a second line.
- Exercise 2 - Deleting text (4/4, self-reported). Removed the comma and `learning`, then deleted and restored the second line.
- [x] Exercise 3 - Copying and pasting whole lines (4/4). All four lines matched the expected order.
- [x] Exercise 4 - Saving and quitting (4/4 based on final output). The saved file contained the first two lines in order.
- Total score - 16/16.

# Lab 06: Users and Groups

## Progress

- [x] Exercise 1 - Create and verify two test accounts (4/4).
- [x] Exercise 2 - Both users joined `devteam` and retained their existing memberships (4/4).
- [x] Exercise 3 - Removed both accounts, their home directories and the test group (4/4).
- Total score - 12/12.

## Output before adding devteam

```text
$ id devtest1
uid=1002(devtest1) gid=1002(devtest1) groups=1002(devtest1),100(users)
$ id devtest2
uid=1003(devtest2) gid=1003(devtest2) groups=1003(devtest2),100(users)
```

## Output after adding devteam

```text
$ groups devtest1 devtest2
devtest1 : devtest1 users devteam
devtest2 : devtest2 users devteam
```

## Offboarding and verification

- Ran `sudo gpasswd -d devtest1 devteam`. Then `getent group devteam` returned `devteam:x:1004:devtest2`, leaving only the second user listed.
- Corrected `-- remove-home` to `--remove-home` and ran `sudo deluser --remove-home` for each test account.
- Ran `sudo groupdel devteam`. Both account lookups and the group lookup returned status 2 (entry not found). Neither home directory remained under `/home`.

## Challenges

- `grep /etc/group` waited for input. Pressed `Ctrl+C` and used `grep devteam /etc/group` to supply both the pattern and the file.
