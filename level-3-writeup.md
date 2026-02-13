# Bandit Level 3 Write-up

## Objective
Find the password for the next level.

---

## Approach

After logging into the server via SSH, I listed the files in the home directory:
I noticed a directory named `inhere`.

I navigated into it:
Running `ls` did not show any visible files.  
This suggested there might be hidden files.

To list hidden files, I used:
This revealed a hidden file starting with a dot (`.`).

---

## Solution

The password was stored inside the hidden file.

I used:
This returned the password for the next level.

---

## Key Concepts Practiced

- Understanding hidden files in Linux
- Using `ls -la` to reveal hidden files
- Basic directory navigation
- Reading file contents via command line

---

## What I Learned

Many files in Linux systems can be hidden using dot prefixes.  
Enumeration is essential - always check for hidden files when nothing appears visible.
