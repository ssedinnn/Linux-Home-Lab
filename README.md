# Linux Home Lab

A collection of hands-on Linux home lab projects focused on Ubuntu Server, Linux system administration, command-line operations, networking, security, user management, automation, and IT troubleshooting.

This repository documents my continued development of practical Linux administration and IT support skills through a virtualized Linux server environment.

## About

I built this Linux home lab to gain hands-on experience with Linux operating systems and administrative tasks commonly encountered in IT support and system administration environments.

Using Ubuntu Server and Oracle VirtualBox, I have built a Linux environment to practice server installation, system configuration, command-line administration, file management, user and group administration, advanced file permissions, group-based access control, networking, and troubleshooting.

As I continue expanding this environment, I plan to explore Linux package management, system services, SSH remote access, system logs, Bash scripting, and automation.

Each lab includes step-by-step documentation, screenshots, challenges encountered, troubleshooting performed, and key concepts learned.

## Lab Environment

- **Hypervisor / Virtualization:** Oracle VirtualBox
- **Server Operating System:** Ubuntu Server 26.04.1 LTS
- **Server Hostname:** `ubu-srv-01`
- **Administrator Account:** `labadmin`
- **Network Configuration:** NAT (Network Address Translation)
- **Remote Administration:** OpenSSH Server
- **Command-Line & Administration Tools:** Linux Terminal, Bash, APT, `sudo`, `hostname`, `ip`, `ping`
- **File & Permission Management:** `chmod`, `chown`, `chgrp`, `ls`, `umask`
- **User & Group Management:** `adduser`, `deluser`, `usermod`, `groupadd`, `gpasswd`, `id`, `groups`, `getent`
- **Password & Account Security:** `passwd`, `chage`
- **Advanced Access Control:** SetGID (SGID), `getfacl`, `setfacl`, Default ACLs

## Skills Demonstrated

- Ubuntu Server Installation & Configuration
- Linux Virtual Machine Deployment
- Oracle VirtualBox Configuration
- Linux Server Administration Fundamentals
- Virtual Machine Resource Allocation
- NAT Network Configuration
- Linux Administrator Account Setup
- OpenSSH Server Installation
- Linux Command-Line Fundamentals
- Linux System Information Verification
- Network Interface & IP Address Inspection
- Basic Network Connectivity Testing
- Linux Package Management with APT
- System Package Updates & Upgrades
- Administrative Commands with `sudo`
- Linux Filesystem Navigation
- File & Directory Creation
- File Copying, Moving & Renaming
- File & Directory Deletion
- Text File Editing with GNU Nano
- File Content Viewing & Inspection
- File Ownership & Permission Fundamentals
- Linux File Permission Management with `chmod`
- File & Group Ownership Management with `chown` and `chgrp`
- Linux User Account Creation & Management
- Linux User Account Modification & Deletion
- Linux Password Management & Resets
- Password Expiration & Forced Password Changes
- Linux Group Creation & Administration
- Group Membership Assignment & Removal
- User & Group Identity Verification
- Linux Home Directory Management
- User Data Preservation During Account Deletion
- Administrative Privilege Assignment & Removal
- Linux Account Password Locking & Unlocking
- User Authentication & Access Verification
- Departmental Shared Directory Configuration
- Group-Based Access Control
- Numeric & Symbolic Permission Configuration
- SetGID Configuration & Group Ownership Inheritance
- Default Permission Management with `umask`
- Access Control List (ACL) Configuration & Removal
- Default ACL Configuration & Permission Inheritance
- Authorized & Unauthorized Access Testing
- Linux Permission & Access Troubleshooting
- Implementation of the Principle of Least Privilege
- Virtual Machine Snapshot Management
- Technical Documentation

## Lab Projects

### Lab 01 – Ubuntu Server Installation and Initial Configuration

- Downloaded and installed Ubuntu Server 26.04.1 LTS in Oracle VirtualBox, manually configuring the virtual machine, storage, operating system, and administrator account.
- Configured NAT networking to provide internet connectivity for software installation, package updates, and access to Ubuntu repositories.
- Installed OpenSSH Server to prepare the environment for future remote administration exercises.
- Verified the Ubuntu Server installation through the command-line interface and performed system package updates using APT.
- Created a VirtualBox snapshot to establish a recovery point before beginning future Linux administration labs.

### Lab 02 – Linux File Management and Navigation

- Practiced navigating the Linux filesystem using commands such as `pwd`, `ls`, and `cd` to locate directories and inspect their contents.
- Created and organized directories and text files using `mkdir`, `touch`, and `echo` to practice basic filesystem management.
- Copied, renamed, and moved files and directories using `cp` and `mv`, including creating backup copies of existing files.
- Edited text files using GNU Nano and inspected file contents using `cat`, `less`, `head`, `tail`, and `wc`.
- Practiced removing files and directories using `rm` and `rmdir`, including interactive deletion and recursive removal.
- Examined and modified Linux file permissions using `ls -l` and `chmod`, and practiced changing file ownership using `chown`.

### Lab 03 – Linux User and Group Administration

- Created and managed Linux user accounts using `adduser`, `usermod`, and `deluser`, while verifying account information, user IDs, group IDs, and home directories.
- Practiced resetting user passwords, configuring password expiration, and requiring users to change their passwords during their next login using `passwd` and `chage`.
- Created Linux groups using `groupadd` and managed supplementary group memberships using `usermod` and `gpasswd`.
- Tested password-based account locking and unlocking using `passwd -l` and `passwd -u`, verifying authentication restrictions and restored access through login attempts.
- Practiced deleting user accounts with and without removing their home directories, including preserving existing user data before recreating accounts.
- Granted and removed administrative privileges through the `sudo` group, verifying authorized and unauthorized access to administrative commands.
- Validated user account configurations, group memberships, password status, and administrative privileges to ensure security changes were applied successfully.

### Lab 04 – Linux File Permissions and Group-Based Access Control

- Built a simulated business environment consisting of two departments, Accounting and IT Support, with four employee accounts, departmental groups, and shared directories.
- Configured file and directory ownership using `chown` and `chgrp`, and implemented group-based access restrictions using numeric and symbolic permissions with `chmod`.
- Tested authorized and unauthorized access across all four employee accounts, verifying departmental access restrictions and collaboration between members of the same group.
- Configured SetGID on departmental directories to automate group ownership inheritance for newly created files and subdirectories.
- Examined and modified default file and directory permissions using `umask`, testing how different permission masks affect departmental collaboration.
- Configured and removed individual Access Control List (ACL) entries using `getfacl` and `setfacl` to grant temporary read-only access without modifying existing group memberships.
- Investigated unintended file access caused by the interaction between directory traversal permissions and existing file permissions, demonstrating the importance of reviewing permissions when configuring ACLs.
- Configured default ACLs to automate permission inheritance for newly created departmental resources, verifying group collaboration and unauthorized access restrictions.

## Repository Goals

The purpose of this repository is to:

- Gain hands-on experience with Linux operating systems and server administration.
- Develop confidence using the Linux command-line interface.
- Practice Linux user and group administration.
- Learn Linux file management, permissions, and access control.
- Implement secure group-based access management.
- Develop Linux networking and troubleshooting skills.
- Gain experience configuring and managing Linux services.
- Learn Bash scripting and automation.
- Practice secure remote administration using SSH.
- Develop independent research and technical problem-solving skills.
- Improve technical documentation and troubleshooting skills.
- Apply Linux administration concepts in a practical lab environment.
- Build a technical portfolio demonstrating continued learning and hands-on experience.

## What's Next

I plan to continue expanding the environment with projects focused on:

- Linux Package & Service Management
- Linux Process Management
- Linux System Logs & Troubleshooting
- Linux Networking & Troubleshooting
- SSH Remote Administration
- Bash Scripting & Automation
- Linux Firewall Configuration
- Linux Web Server Deployment
- Linux Backup & Recovery
- Linux Client Deployment & Networking
- Windows & Linux Integration

## Feedback

I'm continuously learning and expanding this environment as I develop my Linux administration, networking, security, automation, and troubleshooting skills. Suggestions for improvements or future lab projects are always welcome.
