Certainly! Below is a detailed WIKI article for the "BlueMacTriage" project on GitHub.

---

# BlueMacTriage Wiki

Welcome to the **BlueMacTriage** wiki! This project contains a comprehensive Mac forensics triage bash script, `macTriage.sh`, designed for Intel-based Macs. The script helps gather essential forensic data from a suspect system, aiding in initial forensic investigations.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
- [Script Details](#script-details)
- [Output](#output)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)

## Overview

**BlueMacTriage** is a forensic triage tool that collects a variety of information from a macOS system. It is useful for incident responders, forensic analysts, and security professionals who need to quickly gather preliminary data for further analysis.

## Features

The `macTriage.sh` script includes the following features:

- Collects detailed system information
- Gathers user and group information
- Captures running processes and network connections
- Lists installed applications
- Collects system logs
- Retrieves browser history (Safari, Chrome, Firefox)
- Identifies persistence mechanisms (LaunchDaemons, LaunchAgents, cron jobs)
- Captures detailed network configurations
- Gathers disk and file system information
- Checks security settings (SIP, FileVault, Gatekeeper)
- Captures clipboard data
- Hashes important binaries and system files
- Zips the collected data and cleans up the temporary directory

## Installation

### Prerequisites

- Ensure you have `git` installed on your system to clone the repository.
- You need root privileges to run the script as it requires access to system files and logs.

### Steps

1. Clone the repository:

    ```bash
    git clone https://github.com/fulco/BlueMacTriage.git
    ```

2. Navigate to the repository directory:

    ```bash
    cd BlueMacTriage
    ```

3. Make the script executable:

    ```bash
    chmod +x macTriage.sh
    ```

## Usage

Run the script with root privileges to ensure it can access all necessary system files and logs:

```bash
sudo ./macTriage.sh
```

The script will create a directory in `/tmp` with the collected forensic data. The directory name will include the date and time the script was run, for example: `/tmp/mac_forensics_(date +%Y%m%d_%H%M%S)`.

Once the data is collected, the script will zip the directory and save it as `/tmp/mac_forensics_(date +%Y%m%d_%H%M%S).zip`. The temporary directory will then be cleaned up.

## Script Details

### Main Functions

#### collect_system_info

Collects detailed system information using `system_profiler` and `uname`.

#### collect_user_info

Gathers user and group information using `dscl`.

#### collect_processes_network

Captures running processes and open network connections using `ps`, `lsof`, and `netstat`.

#### collect_installed_apps

Lists installed applications from the `/Applications` directory.

#### collect_system_logs

Collects various system logs including system, kernel, install, application firewall, and secure logs.

#### collect_browser_history

Retrieves browser history from Safari, Chrome, and Firefox.

#### collect_persistence_mechanisms

Identifies common persistence mechanisms like LaunchDaemons, LaunchAgents, and cron jobs.

#### collect_network_configurations

Captures detailed network configurations, DNS settings, and proxy configurations.

#### collect_disk_info

Gathers disk usage, mounted volumes, and detailed disk information.

#### collect_security_settings

Checks the status of System Integrity Protection (SIP), FileVault, and Gatekeeper.

#### capture_clipboard_data

Captures the current contents of the clipboard.

#### hash_binaries

Hashes important binaries and system files to detect tampering.

### Zipping and Cleanup

The script zips the collected data and removes the temporary directory:

## Output

The script collects and stores data in the following files within the output directory:

- `system_info.txt`: Detailed system information
- `users.txt`: List of users
- `groups.txt`: List of groups
- `user_details.txt`: Detailed information for each user
- `processes.txt`: List of running processes
- `open_files.txt`: List of open files
- `network_connections.txt`: Network connections
- `installed_apps.txt`: List of installed applications
- `system.log`: System log
- `kernel.log`: Kernel log
- `install.log`: Install log
- `appfirewall.log`: Application firewall log
- `secure.log`: Secure log
- `Safari_History`: Safari history files
- `Chrome_History`: Chrome history files
- `Firefox_History`: Firefox history files
- `launchdaemons.txt`: List of LaunchDaemons
- `launchagents.txt`: List of LaunchAgents
- `crontab.txt`: User's crontab
- `cronjobs.txt`: List of cron jobs
- `network_config.txt`: Network configuration
- `dns_config.txt`: DNS configuration
- `proxy_config.txt`: Proxy configuration
- `disk_usage.txt`: Disk usage
- `disk_list.txt`: List of disks
- `disk_info.txt`: Detailed disk information
- `sip_status.txt`: System Integrity Protection status
- `filevault_status.txt`: FileVault status
- `gatekeeper_status.txt`: Gatekeeper status
- `clipboard.txt`: Clipboard data
- `bin_hashes.txt`: Hashes of important binaries

## Contributing

Contributions are welcome! Please fork the repository and submit a pull request for any improvements or additional features.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## Contact

For any questions or feedback, please reach out to Fulco at security@fulco.net.
