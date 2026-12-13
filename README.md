\# OverTheWire Bandit Writeup



My notes and solutions for the \[OverTheWire Bandit](https://overthewire.org/wargames/bandit/) wargame.

Passwords are not included, as per OverTheWire's rules.



\*\*Progress:\*\* Levels 0–6



\---



\## Level 0

\*\*Goal:\*\* Log in with SSH to `bandit.labs.overthewire.org` on port 2220.



\*\*Solution:\*\*

```

ssh bandit0@bandit.labs.overthewire.org -p 2220

```

Also works: `ssh bandit.labs.overthewire.org -p 2220 -l bandit0`



\*\*Learned:\*\* `-p` sets the port and `-l` sets the username. `user@host` is the more common format. The password doesn't show while typing.



\---



\## Level 0 → 1

\*\*Goal:\*\* The password is in a file called `readme` in the home directory.



\*\*Solution:\*\*

```

ls

cat readme

```



\*\*Learned:\*\* Commands are case-sensitive (`ls` works, `Ls` doesn't).



\---



\## Level 1 → 2

\*\*Goal:\*\* The password is in a file called `-`.



\*\*Attempts:\*\*

\- `cat -` → got stuck, because `-` on its own means "read from the keyboard". Exited with `Ctrl + C`.

\- `cd ./-` → failed, because `-` is a file, not a folder.



\*\*Solution:\*\*

```

cat ./-

```



\*\*Learned:\*\* `./` means "in this folder", so it turns `-` into a path to a file instead of a special symbol.



\---



\## Level 2 → 3

\*\*Goal:\*\* The password is in a file called `--spaces in this filename--`.



\*\*Attempts:\*\*

\- `cat ./--spaces in this file--` → the spaces split the name into separate words, plus a typo ("file" vs "filename").

\- `cat '--spaces in this filename--'` → quotes fixed the spaces, but `--` was read as an option.

\- `cat ./'--space in this filename--'` → right approach, but a typo ("space" vs "spaces").



\*\*Solution:\*\*

```

cat ./'--spaces in this filename--'

```



\*\*Learned:\*\* Quotes keep a name with spaces together. `./` stops a leading dash being read as an option. Pressing \*\*Tab\*\* auto-completes filenames and avoids typos.



\---



\## Level 3 → 4

\*\*Goal:\*\* The password is in a hidden file in the `inhere` directory.



\*\*Attempts:\*\*

\- `cat inhere` → failed, because `inhere` is a directory.

\- `ls` / `ls -l` inside `inhere` → showed nothing, because the file is hidden.

\- `ls -la` → found the file `...Hiding-From-You`.

\- `cat Hiding-From-You`, `cat ./.Hiding-From-You` → failed because the name starts with \*\*three\*\* dots.



\*\*Solution:\*\*

```

cd inhere

cat ...Hiding-From-You

```



\*\*Learned:\*\* Files starting with `.` are hidden and only show with `ls -a`. `.` means this folder and `..` means the parent folder, but `...` is just part of a name.



\---



\## Level 4 → 5

\*\*Goal:\*\* The password is in the only human-readable file in `inhere`.



\*\*Attempts:\*\*

\- `cat ./--file00` → the files start with one dash, not two.

\- `cat./file01` → no space after `cat`, so bash treated it as one command.

\- `./-file03` → permission denied, because without `cat` it tries to \*run\* the file.

\- `cat ./-file00` through `./-file07` → brute forced until `-file07` showed readable text.



\*\*Solution:\*\*

```

cd inhere

file ./\*

cat ./-file07

```

`file ./\*` showed `-file07` was the only `ASCII text` file.



\*\*Learned:\*\* `file` shows what type of data a file holds (`data` = binary, `ASCII text` = readable). `\*` is a wildcard for every file in the folder. Checking file types is faster than opening every file.



\---



\## Level 5 → 6

\*\*Goal:\*\* The password is in a file under `inhere` that is human-readable, 1033 bytes, and not executable.



\*\*Attempts:\*\*

\- `./inhere`, `./file\*`, `./find\*` → `./` tries to run something; commands should be typed on their own.

\- `file ./\*` → only showed directories.

\- `du ./\*` → showed folder sizes, not file sizes.

\- `find ./\*` → listed every file, which was too many to check.

\- `find n 1033` / `find -n 1033` → `n` in the man page is a placeholder for the number.

\- `find . -size 1033c` → found `./maybehere07/.file2`.

\- `cd ./maybehere07/.file2` → `cd` only works on folders.

\- `cat ./-file2` → opened the wrong file (dash instead of dot).



\*\*Solution:\*\*

```

find . -size 1033c

cat ./maybehere07/.file2

```



\*\*Better one-command version (checks all three properties):\*\*

```

find . -type f -size 1033c ! -executable

```



\*\*Learned:\*\*

\- `find` filters by properties instead of listing everything

\- `-size` needs a unit letter, and `c` = bytes (the default is not bytes)

\- `-type f` = files only, and `!` = not

\- `find` gives the full path, so it can go straight into `cat`

\- In `ls -la`, an `x` in the permissions means executable (e.g. `-rwxr-x---`)

\- `.file2` and `-file2` are different files, so check names carefullyS

