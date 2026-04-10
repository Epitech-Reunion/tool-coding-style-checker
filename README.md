# Coding Style Checker

Small cross-platform wrapper scripts for running the Epitech coding style checker in Docker.

The repository does not implement the checker itself. It provides two launchers:

- [`coding-style.sh`](./coding-style.sh) for Linux and other Unix-like systems
- [`coding-style.ps1`](./coding-style.ps1) for Windows PowerShell

Both scripts download and run the official Docker image `ghcr.io/epitech/coding-style-checker:latest`, mount a delivery folder, and generate a `coding-style-reports.log` file in the report directory.

## What it does

The checker analyzes a project directory and writes coding style violations to:

```text
REPORTS_DIR/coding-style-reports.log
```

Each script:

1. resolves the delivery and report paths
2. removes any previous `coding-style-reports.log`
3. pulls the latest Docker image
4. runs the checker inside a container
5. prints a short summary if a report file was generated

## Requirements

### Linux

- Docker
- `sudo` access for Docker commands
- `readlink` and standard POSIX shell tools

### Windows

- Docker Desktop or another Docker installation
- PowerShell

## Usage

### Linux

```bash
./coding-style.sh DELIVERY_DIR REPORTS_DIR
```

Example:

```bash
./coding-style.sh ../my-project ./reports
```

### Windows

```powershell
.\coding-style.ps1 -Delivery DELIVERY_DIR -Reports REPORTS_DIR
```

Example:

```powershell
.\coding-style.ps1 -Delivery ..\my-project -Reports .\reports
```

## Output

After a successful run, the report directory contains:

- `coding-style-reports.log`

The Linux script also prints a quick count of major, minor, and info findings when the log file exists.

## Notes

- Existing reports are overwritten.
- The Linux script pulls the latest checker image before every run.
- The Linux script enables the SELinux `:z` volume flag automatically when the host is enforcing SELinux.
- The checker runs in Docker, so the project files do not need to be installed locally in the checker environment.

## Files

- [`coding-style.sh`](./coding-style.sh)
- [`coding-style.ps1`](./coding-style.ps1)
