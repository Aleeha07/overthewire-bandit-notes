# Level 9 → 10

## Goal
Find the human-readable password in data.txt, 
preceded by several "=" characters.

## My Approach
First tried `strings data.txt` alone — too much output, 
couldn't find the password easily.

Then combined it with grep to filter for the specific 
pattern mentioned in the level (the "=" characters).

## Commands Used
```bash
strings data.txt | grep "===="
```

- `strings` = extracts human-readable text from the file
  (filters out binary/non-printable characters)
- `grep "===="` = searches only for lines containing 
  multiple "=" characters, narrowing down the output
- `|` = pipes output of `strings` directly into `grep`

## What I Learned
`strings` alone gives too much noise in binary/mixed files.
Piping it into `grep` with a pattern from the level's 
instructions narrows it down to exactly what I need.
