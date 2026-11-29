# File Cleanup Exercise — PRO-C99

Walks a supplied directory and removes files and directories whose reported `st_ctime` is at least 30 days old.

## Setup and usage

Use Python 3 and run commands from the repository root.

Use a disposable test directory. Deletion is permanent and removing a qualifying directory also deletes its contents. `st_ctime` means metadata change time on Unix and can behave differently on Windows.

```sh
python removeFiles.py
```

## Repository contents

- [removeFiles.py](removeFiles.py)
