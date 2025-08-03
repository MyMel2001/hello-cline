---
description: For safety reasons, restrict certain high-risk commands while
  allowing safe automation of others.
alwaysApply: true
---

Allow automated execution for: 
- Reading files and folders
- Searching for files/folders
- Removing single files or folders at a time with rm
- Installing packages in venv/project context (pip install, npm i, etc.)

Block execution of:
- Erasing entire databases
- Uninstalling system/package dependencies
- Running rm -rf on multiple directories simultaneously

If blocked commands are requested, deny them. For allowed commands that fail, retry indefinitely until completion or indefinite failure.