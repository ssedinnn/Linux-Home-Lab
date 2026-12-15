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

![Counting Installed Packages](img/Counting_Installed_Packages.webp)

![Verifying ACL Package](img/Verifying_ACL_Package.webp)

![Verifying OpenSSH Packages](img/Verifying_OpenSSH_Packages.webp)

![Checking Apache Installation](img/Checking_Apache_Installation.webp)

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

## **Challenges**

## **What I Learned**

## **Next Steps**
