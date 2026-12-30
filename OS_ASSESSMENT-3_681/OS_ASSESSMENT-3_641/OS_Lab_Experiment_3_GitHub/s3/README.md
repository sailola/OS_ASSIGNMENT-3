# Operating Systems Lab — Experiment 3

## System Calls Using Python

This folder contains the source files for Experiment 3.

### Files

- `process_demo.py` — demonstrates `os.fork()`, process identifiers, `os.execlp()`, and `os.wait()`.
- `copy_demo.py` — demonstrates file copying with `os.open()`, `os.read()`, `os.write()`, and `os.close()`.
- `source.txt` — sample input file for the file-copy program.

### Environment

The process demonstration uses `os.fork()` and is intended for Linux or WSL Ubuntu. It does not run directly in standard Windows Command Prompt or PowerShell.

### Commands (for reference)

```bash
python3 process_demo.py
python3 copy_demo.py source.txt destination.txt
```

The file-copy program refuses to overwrite an existing destination by using `os.O_EXCL` with `os.O_CREAT`.
