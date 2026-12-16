# OverTheWire Bandit

## Bandit Level 0

**My Solution:**
```
bandit.labs.overthewire.org -p 2220 -l bandit0
```

**Ideal solution:**
```
ssh bandit0@bandit.labs.overthewire.org -p 2220
```

---

## Bandit Level 0 → Level 1

**My solution:**
1. Ls to list files in directory
2. Located readme file
3. cat readme to read contents inside the file

---

## Bandit Level 1 → Level 2

**My attempts:**

`cat -`
This did not work because you cannot cat files which start with "-"

`cd ./-`
this doesn't work because - is not a directory

**Solution after hint:**
```
cat ./-
```

---

## Bandit Level 2 → Level 3

**My attempts:**

`cat ./--spaces in this file--`

**Solution:**
Found after searching spaces in filename
```
cat ./'--spaces in this filename--'
```

---

## Bandit Level 3 → Level 4

**My attempts:**

`ls` and `ls -l` showed only a folder called inhere

`cat inhere`
This did not work because inhere is a directory, not a file

`cd ./inhere` then `ls` and `ls -l`
Showed nothing because the file is hidden (name starts with a dot)

`ls -la`
Showed the hidden file: `...Hiding-From-You`

`cat Hiding-From-You`
`cat ./.Hiding-From-You`
`cat 'Hiding-From-You'`
These did not work because the filename starts with three dots and I left them out or only used one

**Solution:**
```
cd inhere
cat ...Hiding-From-You
```

**What I learned:**
- Files starting with "." are hidden and only show with `ls -a`
- The dots are part of the filename, so they have to be typed exactly
- `.` means this folder and `..` means the parent folder, but `...` is just part of a name
- Tab completion fills in exact filenames and avoids typos

---

## Bandit Level 4 → Level 5

**My attempts:**

`cat ./-file00` to `cat ./-file07`
Opened each file one by one until -file07 showed readable text

**Solution:**
```
cd inhere
file ./*
cat ./-file07
```
`file ./*` showed -file07 was the only ASCII text file

**What I learned:**
- The file command shows what type of data a file contains
- "data" means unreadable binary, "ASCII text" means human-readable
- Checking file types first is faster than opening every file
- Running `./filename` tries to execute a file, cat reads it

---

## Bandit Level 5 → Level 6

**My attempts:**

`cd ./inhere` then `ls -la`
Showed 20 folders (maybehere00 to maybehere19), too many to check by hand

`file ./*`
Only showed that everything was a directory, did not look inside them

`du ./*`
Showed the size of each folder, not the files inside

`find ./*`
Listed every file in every folder, but too many results to go through

`find n 1033` and `find -n 1033`
Did not work because n in the man page is a placeholder for the number, not something to type

`find . -size 1033c`
Found `./maybehere07/.file2`

`cat ./-file2`
Showed a huge block of random text because I opened -file2 (dash) instead of .file2 (dot)

**Solution:**
```
find . -size 1033c
cat ./maybehere07/.file2
```

**Better one-command version checking all properties:**
```
find . -type f -size 1033c ! -executable
```

**What I learned:**
- find can filter by properties instead of listing everything
- `-size` needs a unit letter, c means bytes (default is not bytes)
- `-type f` only shows files, `! -executable` means not executable
- find gives the full path, so it can go straight into cat without cd
- `ls -la` permissions show executable files with an x (e.g. `-rwxr-x---`)
- Check filenames carefully: `.file2` and `-file2` are different files

---

## Bandit Level 6 → Level 7

**Goal:** The password is stored somewhere on the server in a file that is owned by user `bandit7`, owned by group `bandit6`, and 33 bytes in size.

**Attempts:**
- Wasn't sure where to start, since `find .` only searches the current folder and the file could be anywhere on the server.
- `find /` with no filters → listed every file on the whole server. Stopped it with `Ctrl + C`.

**Solution:**
```
find / -user bandit7 -group bandit6 -size 33c
cat <path from the result>
```
Most of the output was "Permission denied" errors. The one line without an error was the password file.

**Cleaner version (hides the errors):**
```
find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
```

**Learned:**
- `/` is the top folder of the whole system, so `find /` searches everything
- `-user` and `-group` filter by who owns a file
- Each property in the goal becomes its own filter in `find`
- "Permission denied" just means bandit6 isn't allowed into that folder
- `2>/dev/null` sends error messages away so only real results show

---

## Bandit Level 7 → Level 8

**Goal:** The password is in `data.txt` next to the word `millionth`.

**Attempts:**
- `cat data.txt` → printed thousands of lines, too many to search by eye.
- `strings millionth` → failed, because `strings` expects a filename and `millionth` is a word inside the file, not a file.

**Solution:**
```
grep millionth data.txt
```

**Learned:**
- `grep [word] [file]` searches inside a file and only shows matching lines
- Commands like `cat` and `strings` take filenames, not words to search for
- `grep` is much faster than reading through a large file by hand

---

## Bandit Level 8 → Level 9

**Goal:** Password is in data.txt and is the only line that occurs once

**Attempts:**
- `uniq data.txt -u` → still showed lots of lines, uniq only compares each line with the one directly above it, and the duplicates were spread out
- Wasn't sure how to group duplicates together or combine two commands

**Solution:**
```
sort data.txt | uniq -u
```

**How it works:**
- `sort data.txt` puts lines in alphabetical order so duplicates sit next to each other
- `|` (pipe) sends the sorted output into the next command
- `uniq -u` prints only lines that appear once

**Learned:** uniq only finds duplicates on neighbouring lines so sort first. `|` passes output from one command to another. No filename needed when reading from a pipe. Pipes can chain multiple commands

---

## Bandit Level 9 → Level 10

**Goal:** Password is in data.txt in one of the few human-readable strings, preceded by several = characters

**Attempts:**
- Wasn't sure if grep alone would work. data.txt is mostly binary, so grep on its own would likely just say "binary file matches"
- Thought uniq might be needed, but this level isn't about duplicates

**Solution:**
```
strings data.txt | grep "="
```

**How it works:**
- `strings data.txt` pulls out only the human-readable text from the file
- `|` sends that text into the next command
- `grep "="` shows only lines containing =
- The password is on the line with several = signs before it

---

## Bandit Level 10 → Level 11

**Goal:** Password is in data.txt, which contains base64 encoded data

**Attempts:**
- Knew base64 was needed but wasn't sure what it actually did
- `cat data.txt` showed scrambled-looking text made of letters, numbers and = at the end

**Solution:**
```
base64 -d data.txt
```

**How it works:**
- base64 rewrites data using only 64 safe characters (A-Z, a-z, 0-9, + and /), with = as padding
- By default the base64 command encodes, `-d` decodes it back to normal text
- Example: `hello` → `aGVsbG8=` (encoded), `aGVsbG8=` → `hello` (decoded)

**Learned:** Base64 is encoding, not encryption. There's no key, anyone can reverse it. An = at the end of scrambled text is a common sign of base64. Used for sending data through text-only systems like email attachments

---

## Bandit Level 11 → Level 12

**Goal:** Password is in data.txt, where all letters have been rotated by 13 positions (ROT13)

**Attempts:**
- `cat data.txt | tr 'a-z' 'A-Z'` → only turned lowercase into uppercase, not a rotation
- `cat data.txt | 'A-Na-z' 'N-Za-m` → missing tr, first set stopped at N, second set missing the wrap-around, missing closing quote

**Solution:**
```
cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

**How it works:**
- ROT13 shifts every letter 13 places along the alphabet and wraps around after Z
```
A B C D E F G H I J K L M N O P Q R S T U V W X Y Z
N O P Q R S T U V W X Y Z A B C D E F G H I J K L M
```
- tr (translate) swaps each character in the first set for the matching one in the second set
- First set: `A-Za-z` (normal alphabet)
- Second set: `N-ZA-Mn-za-m` (alphabet starting at N, wrapping back to A-M)
- tr doesn't accept a filename, so cat prints the file and `|` feeds it into tr

**Learned:** ROT13 is the same both ways (applying it twice gets the original back) since 13 is half of 26. tr can use ranges like A-Z. Numbers and symbols aren't changed by ROT13. Some commands only read from a pipe, not from a filename
