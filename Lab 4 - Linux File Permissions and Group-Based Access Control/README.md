# Lab 4 - Linux File Permissions and Group-Based Access Control

## **Objective**

Learn how to configure and manage Linux file ownership, directory permissions, group-based access control, and advanced security permissions to protect shared resources in a simulated business environment.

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


### *Step 1 - Create Department Groups and Employee Accounts*

![Department Group Creation](img/Department_Group_Creation.png)

![Employee Account Creation](img/Employee_Account_Creation.png)

![Department Group Membership Assignment](img/Department_Group_Membership_Assignment.png)

I began by creating a simulated business environment consisting of two departments: Accounting and IT Support. Each department would have its own group and two employee accounts, which would later be used to configure and test group-based file permissions and access restrictions.

First, I ran the following commands to check whether the department groups already existed:

```bash
getent group accounting
getent group itsupport
```

- **`getent group accounting`** – Checks whether the `accounting` group exists and displays its group information if found.
- **`getent group itsupport`** – Checks whether the `itsupport` group exists and displays its group information if found.

The results showed that the `itsupport` group already existed from Lab 03 with a GID of `1002`. However, the `accounting` group did not exist.

I then ran the following commands to create and verify the Accounting group:

```bash
sudo groupadd accounting
getent group accounting
```

- **`groupadd`** – Creates a new group on the Linux system.
- **`getent group accounting`** – Verifies that the Accounting group was successfully created.

The results confirmed that the `accounting` group was successfully created with a GID of `1003`.

Next, I created four user accounts to represent employees working in both departments:

```bash
sudo adduser accounting01
sudo adduser accounting02
sudo adduser itsupport01
sudo adduser itsupport02
```

- **`adduser`** – Creates a new user account, configures its home directory, and prompts the administrator to set a password.

For each employee account, I configured a password and left the optional personal information fields blank. These accounts were created as standard users without sudo group membership so that I could accurately test access restrictions later in the lab.

After creating the employee accounts, I assigned each user to their respective department group using the following commands:

```bash
sudo usermod -aG accounting accounting01
sudo usermod -aG accounting accounting02
sudo usermod -aG itsupport itsupport01
sudo usermod -aG itsupport itsupport02
```

- **`usermod`** – Modifies an existing user account.
- **`-a`** – Appends the user to additional supplementary groups without removing their existing group memberships.
- **`-G`** – Specifies the supplementary group or groups that the user should belong to.

I then ran the following commands to verify each employee's group memberships:

```bash
groups accounting01
groups accounting02
groups itsupport01
groups itsupport02
```

- **`groups`** – Displays the primary and supplementary groups that a specified user belongs to.

The results confirmed that both Accounting employees belonged to the `accounting` group and both IT Support employees belonged to the `itsupport` group. Each employee also retained their existing primary group and membership in the `users` group.

Finally, I verified the members of both department groups using the following commands:

```bash
getent group accounting
getent group itsupport
```

The results confirmed the following department group memberships:

| Department Group | GID | Members |
| --- | --- | --- |
| accounting | 1003 | accounting01, accounting02 |
| itsupport | 1002 | itsupport01, itsupport02 |

This step established the foundation for implementing group-based access control. In professional IT environments, administrators commonly organize employees into groups based on their departments or job responsibilities. This simplifies permission management by allowing administrators to assign access to an entire group rather than configuring permissions for each individual user.

These department groups and employee accounts will be used throughout the remainder of the lab to configure shared directories, manage file ownership, and test authorized and unauthorized access.


### *Step 2 - Create Shared Departmental Directories*

![Department Directory Creation](img/Department_Directory_Creation.png)

![Department File Creation and Verification](img/Department_File_Creation_and_Verification.png)

After creating the department groups and employee accounts, I began establishing a directory structure where each department could store and share its files. These directories would later be used to configure file ownership, group-based permissions, and departmental access restrictions.

First, I ran the following command to examine the existing `/srv` directory:

```bash
ls -ld /srv
```

- **`/srv`** – A standard Linux directory intended for storing data provided by system services. In this lab, I used it as the location for departmental shared resources.
- **`-l`** – Displays detailed information, including permissions, ownership, group ownership, and modification dates.
- **`-d`** – Displays information about the directory itself rather than listing its contents.

The results showed that the `/srv` directory was owned by the `root` user and the `root` group.

Next, I created a separate directory for each department using the following commands:

```bash
sudo mkdir /srv/accounting
sudo mkdir /srv/itsupport
```

- **`sudo`** – Executes a command with elevated administrative privileges.
- **`mkdir`** – Creates a new directory.
- **`/srv/accounting`** – The shared directory intended for Accounting employees.
- **`/srv/itsupport`** – The shared directory intended for IT Support employees.

I used `sudo` because the `/srv` directory was owned by `root` and standard users did not have permission to create directories within it.

I then verified that both directories were successfully created using the following command:

```bash
ls -l /srv
```

The results confirmed that both departmental directories existed and were owned by the `root` user and the `root` group. Both directories had the following permissions:

```text
drwxr-xr-x
```

- **`d`** – Indicates that the resource is a directory.
- **`rwx`** – The owner has read, write, and execute permissions.
- **`r-x`** – Members of the owning group have read and execute permissions.
- **`r-x`** – All other users have read and execute permissions.

These permissions are represented numerically as `755`. At this stage, other users could list and navigate both departmental directories but could not create or remove files within them.

Next, I created a sample text file inside each departmental directory using the following commands:

```bash
sudo touch /srv/accounting/financial_report.txt
sudo touch /srv/itsupport/support_tickets.txt
```

- **`touch`** – Creates an empty file if the specified file does not already exist.
- **`financial_report.txt`** – Represents a sample confidential financial report belonging to the Accounting department.
- **`support_tickets.txt`** – Represents sample internal support ticket records belonging to the IT Support department.

After creating the files, I added sample content using the following commands:

```bash
echo "Confidential Accounting Department Report" | sudo tee /srv/accounting/financial_report.txt

echo "Internal IT Support Tickets Records" | sudo tee /srv/itsupport/support_tickets.txt
```

- **`echo`** – Outputs the specified text.
- **`|`** – Known as a pipe, which passes the output of one command as input to another command.
- **`tee`** – Reads input, writes it to a specified file, and displays the same content in the terminal.
- **`sudo tee`** – Executes the `tee` command with administrative privileges, allowing content to be written to files owned by `root`.

I used `sudo tee` because the sample files were owned by `root`, and my current account did not have direct write permissions to them without elevated privileges.

I then ran the following commands to verify the existence, ownership, and permissions of both files:

```bash
ls -l /srv/accounting
ls -l /srv/itsupport
```

The results confirmed that both files were successfully created and were owned by the `root` user and the `root` group. Both files had the following permissions:

```text
-rw-r--r--
```

- **`-`** – Indicates that the resource is a regular file.
- **`rw-`** – The owner has read and write permissions.
- **`r--`** – Members of the owning group have read-only permissions.
- **`r--`** – All other users have read-only permissions.

These permissions are represented numerically as `644`. Although the files represented confidential departmental resources, their current permissions allowed other users to read them. This demonstrated why default Linux permissions may not be sufficient when protecting sensitive departmental information.

Finally, I verified that the sample content was successfully written to both files using the following commands:

```bash
cat /srv/accounting/financial_report.txt
cat /srv/itsupport/support_tickets.txt
```

- **`cat`** – Displays the contents of a file directly in the terminal.

The results displayed the following content:

```text
Confidential Accounting Department Report
Internal IT Support Tickets Records
```

This confirmed that both departmental directories and their sample files were successfully created.

The final directory structure was organized as follows:

```text
/srv/
├── accounting/
│   └── financial_report.txt
└── itsupport/
    └── support_tickets.txt
```

In professional IT environments, departmental directories are commonly used to organize business resources and separate information based on employee responsibilities. However, creating separate directories alone does not prevent unauthorized access. Administrators must also configure appropriate ownership and permissions to protect sensitive information.

I intentionally left the default ownership and permissions unchanged during this step to establish a baseline before implementing group-based access control in the following steps.


### *Step 3 - Configure File and Directory Ownership*

![Default File and Directory Ownership](img/Default_File_and_Directory_Ownership.png)

![Changing Department Directory Ownership](img/Changing_Department_Directory_Ownership.png)

![Final Department Ownership Verification](img/Final_Department_Ownership_Verification.png)

After creating the departmental directories and their sample files, I began configuring file and directory ownership. The goal of this step was to assign group ownership to the appropriate department while retaining `root` as the user owner.

First, I ran the following commands to examine the existing ownership and permissions of both departmental directories:

```bash
ls -ld /srv/accounting
ls -ld /srv/itsupport
```

- **`ls -ld`** – Displays detailed information about a directory itself, including its permissions, user ownership, and group ownership.

I then examined the ownership and permissions of the files inside each directory:

```bash
ls -l /srv/accounting
ls -l /srv/itsupport
```

- **`ls -l`** – Displays detailed information about the contents of a directory, including file permissions, ownership, group ownership, file sizes, and modification dates.

The results confirmed that both departmental directories and their sample files were owned by the `root` user and the `root` group. Both directories had permissions of `755` (`drwxr-xr-x`), while both files had permissions of `644` (`-rw-r--r--`).

Next, I changed the ownership of the Accounting directory using the following command:

```bash
sudo chown root:accounting /srv/accounting
```

- **`chown`** – Changes the user ownership, group ownership, or both for a file or directory.
- **`root:accounting`** – Specifies `root` as the user owner and `accounting` as the group owner.
- **`/srv/accounting`** – Specifies the directory whose ownership is being modified.

I then verified the ownership change using the following command:

```bash
ls -ld /srv/accounting
```

The results confirmed that the group ownership of the Accounting directory had successfully changed from `root` to `accounting`, while the user owner remained `root`.

For the IT Support directory, I used a different command to modify its group ownership:

```bash
sudo chgrp itsupport /srv/itsupport
```

- **`chgrp`** – Changes the group ownership of a file or directory without modifying its user ownership.
- **`itsupport`** – Specifies the new group owner.
- **`/srv/itsupport`** – Specifies the directory whose group ownership is being modified.

I then verified the change using the following command:

```bash
ls -ld /srv/itsupport
```

The results confirmed that the IT Support directory was now owned by the `root` user and the `itsupport` group.

This introduced me to the difference between the `chown` and `chgrp` commands:

| Command | Change User Ownership | Change Group Ownership |
| --- | --- | --- |
| `chown` | Yes | Yes |
| `chgrp` | No | Yes |

Although both commands can modify group ownership, `chgrp` is useful when only the group owner needs to be changed.

After modifying the ownership of both directories, I examined the ownership of their existing files again:

```bash
ls -l /srv/accounting
ls -l /srv/itsupport
```

The results showed that `financial_report.txt` and `support_tickets.txt` were still owned by the `root` user and the `root` group, even though their parent directories had been assigned to their respective department groups.

This demonstrated that changing the ownership of a directory does not automatically change the ownership of its existing files and subdirectories.

To apply the appropriate ownership to both directories and their contents, I ran the following commands:

```bash
sudo chown -R root:accounting /srv/accounting
sudo chgrp -R itsupport /srv/itsupport
```

- **`-R`** – Stands for recursive, which applies the ownership changes to the specified directory and all files and subdirectories contained within it.
- **`chown -R`** – Recursively modifies user ownership, group ownership, or both throughout a directory structure.
- **`chgrp -R`** – Recursively modifies group ownership throughout a directory structure without changing user ownership.

Although each departmental directory currently contained only one file, recursive ownership management is useful when administering directories containing large numbers of files and subdirectories.

However, recursive commands should be used carefully because they can modify the ownership of numerous resources in a single operation.

Finally, I ran the following commands to verify the ownership and permissions of both departmental directories and their contents:

```bash
ls -ld /srv/accounting
ls -ld /srv/itsupport
ls -l /srv/accounting
ls -l /srv/itsupport
```

The results confirmed the following configuration:

| Resource | User Owner | Group Owner | Permissions |
| --- | --- | --- | --- |
| `/srv/accounting` | root | accounting | 755 |
| `financial_report.txt` | root | accounting | 644 |
| `/srv/itsupport` | root | itsupport | 755 |
| `support_tickets.txt` | root | itsupport | 644 |

Both departmental directories and their sample files were successfully assigned to their respective department groups while retaining `root` as the user owner.

The existing file and directory permissions remained unchanged throughout this step. Although the resources were now associated with their appropriate department groups, users outside those groups could still read the files because the default permissions allowed access to other users.

This step helped me understand the difference between user ownership, group ownership, and file permissions. It also demonstrated how recursive ownership changes can simplify the administration of shared resources.

In professional IT environments, assigning group ownership to departmental resources allows administrators to manage access based on employee group memberships rather than configuring ownership individually for each employee.

I intentionally left the existing permissions unchanged during this step, as the next step would focus on configuring and testing group-based access restrictions using the `chmod` command.

## **Challenges**

## **What I Learned**

## **Next Steps**
