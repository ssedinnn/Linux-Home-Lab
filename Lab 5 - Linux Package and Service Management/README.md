# Lab 5 - Linux Package and Service Management

## **Objective**

Develop practical Linux system administration skills by investigating installed software, managing packages and dependencies, configuring system services, reviewing system logs, and troubleshooting service-related issues.

Unlike previous labs, this lab focuses on independent research and scenario-based learning, where administrative tasks are completed by researching commands, consulting documentation, testing solutions, and verifying results.

## **Environment**

- Hypervisor / Virtualization: Oracle VirtualBox
- Server OS: Ubuntu Server 26.04.1 LTS
- Host OS: Windows
- Virtual Machine: Ubuntu Server #1
- Server Hostname: ubu-srv-01
- Administrator Account: labadmin
- Network Configuration: NAT (Network Address Translation)
- Remote Administration: OpenSSH Server

## **Skills Demonstrated**

## **Steps**

### *Step 1 - Investigating Installed Packages*

![Listing Installed Packages](img/Listing_Installed_Packages.png)

![Counting Installed Packages](img/Counting_Installed_Packages.png)

![Verifying ACL Package](img/Verifying_ACL_Package.png)

![Verifying OpenSSH Packages](img/Verifying_OpenSSH_Packages.png)

![Checking Apache Installation](img/Checking_Apache_Installation.png)

In the Ubuntu Server VM, I conduct a software inventory audit to identify currently installed software packages and verify the installation status of specific packages before performing server maintenance.

I begin by researching how to display installed packages using APT (Advanced Package Tool). I then execute the following command:

```bash
apt list --installed
```

- `apt list` - Displays information about software packages.
- `--installed` - Restricts the output to currently installed packages.

The output displays package names, versions, architectures, repository information, and installation statuses.

Next, I determine the total number of installed packages by combining the previous command with `wc -l`. Initially, the command returns 717 lines. However, I discover that the output includes a header that should not be counted as an installed package.

After further research, I modify the command to exclude the header:

```bash
apt list --installed | grep -v "Listing..." | wc -l
```

- `|` - Passes the output of one command into another command.
- `grep -v` - Excludes lines matching the specified pattern.
- `wc -l` - Counts the number of lines in the remaining output.

The updated command returns 716, representing the total number of installed packages on the server.

I then verify whether the ACL package used in Lab 4 is installed:

```bash
apt list --installed acl
```

The output confirms that the `acl` package is installed and that its current version is `2.3.2-2`.

Next, I investigate whether OpenSSH Server is installed. I initially search for the package using `ssh`, but the command returns no results. After researching the correct package names, I execute the following commands:

```bash
apt list --installed openssh-server
apt list --installed openssh-client
```

The output confirms that both OpenSSH Server and OpenSSH Client are installed.

- `openssh-server` - Allows the server to accept incoming SSH connections.
- `openssh-client` - Allows the system to establish outgoing SSH connections.

The OpenSSH Client package also displays an `[installed,automatic]` status, indicating that APT considers it an automatically installed package.

Finally, I check whether the Apache web server package is installed:

```bash
apt list --installed apache2
```

The command returns no results, confirming that the `apache2` package is not currently installed.

#### Software Inventory Results

| Software / Information | Result |
| --- | --- |
| Total Installed Packages | 716 |
| ACL | Installed |
| ACL Version | 2.3.2-2 |
| OpenSSH Server | Installed |
| OpenSSH Client | Installed |
| Apache Web Server | Not Installed |

Through independent research and command-line investigation, I successfully complete the software inventory audit without installing, removing, or modifying any software packages.

Conducting software inventory audits allows IT administrators to identify installed software, verify package versions, prepare for system maintenance, and maintain accurate records of server configurations.

### *Step 2 - Performing System Updates and Upgrades*

![Updating Package Lists](img/Updating_Package_Lists.png)

I begin by running `sudo apt update` to refresh the local package index using the configured Ubuntu repositories. This retrieves the latest information about available packages and updates without installing or upgrading any software.

![Listing Upgradable Packages](img/Listing_Upgradeable_Packages.png)

I then run `apt list --upgradable` to display the installed packages that have newer versions available. This allows me to review available updates before performing system maintenance.

![Counting Upgradable Packages](img/Counting_Upgradeable_Packages.png)

To determine the total number of packages available for an upgrade, I run `apt list --upgradable 2>/dev/null | grep -vc '^Listing\.\.\.'`.

- `2>/dev/null` - Redirects standard error output to `/dev/null`, preventing warnings from appearing in the terminal.
- `grep -v` - Excludes lines matching the specified pattern.
- `grep -c` - Counts the matching lines.
- `^Listing\.\.\.` - Matches the package listing header at the beginning of a line so it can be excluded from the count.

The output returns 138, indicating that 138 package upgrades are initially available.

![Upgrading System Packages](img/Upgrading_System_Packages.png)

I run `sudo apt upgrade` to download and install available upgrades for the system.

During this process, I encounter a package manager lock caused by Ubuntu's automatic update process. I investigate the issue and wait for the background process to finish before proceeding with the manual upgrade. This issue is explained further in the Challenges section.

After completing the upgrade, the system reports that a newer Linux kernel has been installed.

- Current running kernel: `7.0.0-42-generic`
- Newly installed kernel: `7.0.0-48-generic`

The system requires a reboot to begin using the newly installed kernel.

![Verifying Package Upgrades](img/Verifying_Package_Upgrades.png)

I run `apt list --upgradable` again to verify that no package upgrades remain available. The command returns no packages, confirming that the available upgrades have been installed.

![Checking Reboot Requirement](img/Checking_Reboot_Requirement.png)

Finally, I run `cat /var/run/reboot-required` to determine whether the system requires a restart.

The output displays `*** System restart required ***`, confirming that a reboot is necessary for the installed updates to take full effect.

Regular system updates are an important responsibility for IT administrators because they help maintain system security, stability, and reliability.

## **Challenges**

### *Package Manager Lock Conflict*

![Investigating Package Manager Lock](img/Investigating_Package_Manager_Lock.png)

While attempting to upgrade the system using `sudo apt upgrade`, I encounter a package manager lock on `/var/lib/dpkg/lock-frontend`.

The error indicates that process ID 1638, associated with `unattended-upgrade`, is preventing the manual upgrade from proceeding.

I investigate the issue using the following commands:

- `ps -p 1638 -o pid,etime,%cpu,cmd` - Displays the process ID, elapsed running time, CPU usage, and command associated with the process.
- `sudo tail -n 20 /var/log/unattended-upgrades/unattended-upgrades.log` - Displays the last 20 lines of the automatic update log.

By reviewing the logs, I identify previous package download failures involving HTTP 404 errors, as well as a newer automatic upgrade operation that is currently processing packages.

I also notice that the number of available package upgrades decreases from 138 to 64 while the background process is running.

![Verifying Process Completion](img/Verifying_Process_Completion.png)

I monitor the package installation logs and allow the automatic update process to finish rather than forcefully terminating it or removing the lock file.

Once the process appears to have completed, I run `ps -p 1638` to verify that the process is no longer running. The command returns only the column headers, confirming that the process has ended.

I then proceed with the manual system upgrade and successfully install the remaining available updates.

This challenge teaches me how to investigate package manager conflicts, identify background processes, interpret system logs, and safely resolve issues without interrupting active package installations.
## **What I Learned**

## **Next Steps**
