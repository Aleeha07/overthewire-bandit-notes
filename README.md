# OverTheWire: Bandit Wargame Notes

My personal notes, command breakdowns, and security takeaways from solving the [OverTheWire Bandit](https://overthewire.org/wargames/bandit/) wargame.

> **Disclaimer & OPSEC Note:** To respect OverTheWire's rules and practice good operational security, **no raw passwords or flags are posted in this repository**. All sensitive outputs are redacted (`[REDACTED]`). These notes are strictly for educational documentation.

---

## 🎯 Purpose
This repository tracks my journey learning Linux fundamentals, command-line navigation, file manipulation, and basic security concepts through hands-on CTF-style labs.

---

## 📚 Levels 0–10: Foundational Skills Summary

Below is a quick reference of the core Linux skills I practiced across the first 11 levels (0 through 10):

| Level(s) | Core Topic / Challenge | Key Commands & Concepts Used | Status |
| :--- | :--- | :--- | :--- |
| **0 → 1** | Remote access & reading files | `ssh`, `ls`, `cat` | ✅ Solved |
| **1 → 2** | Files with special names (`-`) | `cat ./-`, redirecting stdin (`cat < -`) | ✅ Solved |
| **2 → 3** | Filenames containing spaces | Escaping characters (`\`), quoting filenames (`"..."`) | ✅ Solved |
| **3 → 4** | Hidden files & directories | `ls -la` (dotfiles) | ✅ Solved |
| **4 → 5** | Identifying human-readable files | `file` command, globbing (`./*`) | ✅ Solved |
| **5 → 6** | Finding files by specific properties | `find` (`-size`, `-readable`, `!-executable`) | ✅ Solved |
| **6 → 7** | Searching by owner, group, and size | `find / -user ... -group ...`, suppressing errors (`2>/dev/null`) | ✅ Solved |
| **7 → 8** | Searching inside large text files | `grep`, piping (`\|`) | ✅ Solved |
| **8 → 9** | Finding unique lines of text | `sort`, `uniq -u` | ✅ Solved |
| **9 → 10** | Extracting text from binary data | `strings`, `grep` | ✅ Solved |
| **10 → 11** | Decoding Base64 data | `base64 -d` | ✅ Solved 
