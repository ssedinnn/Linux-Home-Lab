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

- Linux user and group administration
- Departmental directory and resource management
- File and directory ownership management
- Recursive ownership modification
- Numeric and symbolic permission configuration
- Group-based access control
- SetGID (SGID) configuration and group inheritance
- Default permission management using umask
- Access Control List (ACL) configuration and removal
- Default ACL configuration and permission inheritance
- Authorized and unauthorized access testing
- Permission troubleshooting
- Implementation of the principle of least privilege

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


### *Step 4 - Configure and Test Group-Based Permissions*

![Testing Default Department Access](img/Testing_Default_Department_Access.png)

![Configuring Department Permissions](img/Configuring_Department_Permissions.png)

![Authorized Accounting Access](img/Authorized_Accounting_Access.png)

![Unauthorized Accounting Access](img/Unauthorized_Accounting_Access.png)

![Authorized IT Support Access](img/Authorized_IT_Support_Access.png)

![Unauthorized IT Support Access](img/Unauthorized_IT_Support_Access.png)

![Second Accounting Employee Verification](img/Second_Accounting_Employee_Verification.png)

![Second IT Support Employee Verification](img/Second_IT_Support_Employee_Verification.png)

After assigning the appropriate group ownership to both departmental directories and their contents, I began configuring group-based permissions. The goal of this step was to allow employees to access and modify resources within their own departments while preventing unauthorized access to resources belonging to other departments.

Before modifying the existing permissions, I wanted to determine whether an employee could currently access resources belonging to both departments.

I switched to the `accounting01` user account and ran the following commands:

```bash
su - accounting01
whoami
groups
```

- **`su -`** – Switches to another user account and starts a login shell using that user's environment.
- **`whoami`** – Displays the username of the currently active user account.
- **`groups`** – Displays the primary and supplementary groups that the current user belongs to.

The results confirmed that I was operating as `accounting01` and that the account belonged to the `accounting` group.

Next, I attempted to read the sample files belonging to both departments:

```bash
cat /srv/accounting/financial_report.txt
cat /srv/itsupport/support_tickets.txt
```

- **`cat`** – Displays the contents of a file directly in the terminal.

During my initial attempt to read the Accounting report, I entered the filename incorrectly and received a `No such file or directory` error. After correcting the filename, I successfully accessed the report.

The results confirmed that `accounting01` could read both departmental files, despite not belonging to the `itsupport` group.

This occurred because both directories had permissions of `755`, while both files had permissions of `644`. These permissions allowed users outside the owning groups to navigate the directories and read their contents.

This demonstrated that assigning group ownership alone does not prevent unauthorized access.

I then returned to my administrator account using the following command:

```bash
exit
```

Next, I configured the permissions of both departmental directories using the following commands:

```bash
sudo chmod 770 /srv/accounting
sudo chmod 770 /srv/itsupport
```

- **`chmod`** – Modifies the permissions of a file or directory.
- **`770`** – Grants read, write, and execute permissions to the user owner and owning group while removing all permissions from other users.

The numeric permission values are calculated using the following values:

| Permission | Symbol | Numeric Value |
| --- | --- | --- |
| Read | r | 4 |
| Write | w | 2 |
| Execute | x | 1 |
| No Permissions | - | 0 |

The `770` permission is represented symbolically as:

```text
drwxrwx---
```

- **`d`** – Indicates that the resource is a directory.
- **`rwx`** – The user owner has read, write, and execute permissions.
- **`rwx`** – Members of the owning group have read, write, and execute permissions.
- **`---`** – All other users have no permissions.

For directories, read permissions allow users to list directory entries, write permissions allow users to modify directory entries when combined with execute permissions, and execute permissions allow users to navigate and access resources within the directory.

I then verified the directory permissions using the following commands:

```bash
ls -ld /srv/accounting
ls -ld /srv/itsupport
```

The results confirmed that both departmental directories had successfully been configured with `770` permissions.

Next, I modified the permissions of the existing departmental files:

```bash
sudo chmod 660 /srv/accounting/financial_report.txt
sudo chmod 660 /srv/itsupport/support_tickets.txt
```

- **`660`** – Grants read and write permissions to the user owner and owning group while removing all permissions from other users.

The `660` permission is represented symbolically as:

```text
-rw-rw----
```

- **`-`** – Indicates that the resource is a regular file.
- **`rw-`** – The user owner has read and write permissions.
- **`rw-`** – Members of the owning group have read and write permissions.
- **`---`** – All other users have no permissions.

Execute permissions were not necessary because both resources were regular text files rather than executable programs or scripts.

I then verified the file permissions using the following commands:

```bash
sudo ls -l /srv/accounting
sudo ls -l /srv/itsupport
```

I used `sudo` because the newly configured directory permissions restricted access to the user owner and members of the respective department groups.

The results confirmed the following configuration:

| Resource | User Owner | Group Owner | Permissions |
| --- | --- | --- | --- |
| `/srv/accounting` | root | accounting | 770 |
| `financial_report.txt` | root | accounting | 660 |
| `/srv/itsupport` | root | itsupport | 770 |
| `support_tickets.txt` | root | itsupport | 660 |

After configuring the permissions, I began testing authorized access using the `accounting01` employee account.

```bash
su - accounting01
whoami
groups
```

I then navigated to the Accounting directory and examined its contents:

```bash
cd /srv/accounting
ls -l
```

The results confirmed that `accounting01` could successfully navigate to the directory and list its contents.

Next, I tested whether the employee could read and modify the existing financial report:

```bash
cat financial_report.txt
echo "Report reviewed by accounting01" >> financial_report.txt
cat financial_report.txt
```

- **`echo`** – Outputs the specified text.
- **`>>`** – Appends output to an existing file without overwriting its original contents.
- **`cat`** – Displays the contents of the file, allowing me to verify that the changes were successfully applied.

The results displayed the following content:

```text
Confidential Accounting Department Report
Report reviewed by accounting01
```

This confirmed that the Accounting employee had both read and write access to the financial report.

I then tested whether the employee could create a new file within the departmental directory:

```bash
touch accounting_notes.txt
ls -l
```

- **`touch`** – Creates an empty file if the specified file does not already exist.

The results confirmed that `accounting01` successfully created the `accounting_notes.txt` file.

After verifying authorized access, I attempted to access resources belonging to the IT Support department while still operating as `accounting01`:

```bash
cd /srv/itsupport
ls -l /srv/itsupport
cat /srv/itsupport/support_tickets.txt
touch /srv/itsupport/unauthorized_file.txt
```

These commands tested whether the Accounting employee could navigate to the IT Support directory, list its contents, read its existing files, or create new files.

All four commands returned a `Permission denied` error.

This confirmed that the configured permissions successfully prevented the Accounting employee from accessing resources belonging to the IT Support department.

I then returned to my administrator account:

```bash
exit
```

Next, I repeated the authorized access tests using the `itsupport01` employee account:

```bash
su - itsupport01
whoami
groups
```

I navigated to the IT Support directory and examined its contents:

```bash
cd /srv/itsupport
ls -l
```

I then tested whether the employee could read and modify the existing support ticket records:

```bash
cat support_tickets.txt
echo "Tickets reviewed by itsupport01" >> support_tickets.txt
cat support_tickets.txt
```

The results displayed the following content:

```text
Internal IT Support Tickets Records
Tickets reviewed by itsupport01
```

This confirmed that the IT Support employee had successfully read and modified the departmental file.

I then tested whether the employee could create a new file:

```bash
touch support_notes.txt
ls -l
```

The results confirmed that `itsupport01` successfully created the `support_notes.txt` file.

After verifying authorized access, I attempted to access resources belonging to the Accounting department while still operating as `itsupport01`:

```bash
cd /srv/accounting
ls -l /srv/accounting
cat /srv/accounting/financial_report.txt
touch /srv/accounting/unauthorized_file.txt
```

All four commands returned a `Permission denied` error, confirming that the IT Support employee could not navigate to the Accounting directory, list its contents, read its files, or create new files.

I then returned to my administrator account:

```bash
exit
```

Although the initial tests were successful, I wanted to verify that the configured permissions applied to multiple members of each department group rather than only the first employee account.

I switched to the second Accounting employee and performed the following tests:

```bash
su - accounting02
whoami
groups
cat /srv/accounting/financial_report.txt
cat /srv/itsupport/support_tickets.txt
exit
```

The results confirmed that `accounting02` could successfully read the financial report, including the additional content written by `accounting01`. However, attempting to read the IT Support ticket records returned a `Permission denied` error.

I then repeated the same verification using the second IT Support employee:

```bash
su - itsupport02
whoami
groups
cat /srv/itsupport/support_tickets.txt
cat /srv/accounting/financial_report.txt
exit
```

The results confirmed that `itsupport02` could successfully read the support ticket records, including the additional content written by `itsupport01`. However, attempting to read the Accounting report returned a `Permission denied` error.

The final read-access verification results were as follows:

| Employee Account | Accounting Report | IT Support Records |
| --- | --- | --- |
| accounting01 | Allowed | Denied |
| accounting02 | Allowed | Denied |
| itsupport01 | Denied | Allowed |
| itsupport02 | Denied | Allowed |

These results confirmed that access to the original departmental files was determined by group membership rather than permissions assigned individually to each employee.

During the authorized access tests, I also noticed that the newly created files did not automatically inherit the group ownership of their parent directories.

The newly created files had the following ownership and permissions:

| File | User Owner | Group Owner | Permissions |
| --- | --- | --- | --- |
| accounting_notes.txt | accounting01 | accounting01 | 664 |
| support_notes.txt | itsupport01 | itsupport01 | 664 |

Both files inherited the primary group of the employee who created them rather than the department group associated with their parent directory.

Although the departmental directory permissions continued to prevent unauthorized users from accessing these files through their current paths, the new files did not automatically provide write access to other employees within the same department.

This identified a potential issue when configuring collaborative departmental directories. I intentionally left the ownership and permissions of these newly created files unchanged so that I could address group inheritance and default file permissions in the following steps.

This step helped me understand how Linux evaluates file and directory permissions based on user ownership, group ownership, and permissions assigned to other users. It also demonstrated the importance of testing both authorized and unauthorized access after implementing security changes.

In professional IT environments, group-based access control allows administrators to manage access to shared resources efficiently while enforcing the principle of least privilege. By assigning permissions to department groups, administrators can simplify employee onboarding, offboarding, and access management without configuring permissions individually for every employee.

### *Step 5 - Configuring SetGID for Group Inheritance*

![Configuring SetGID Permissions](img/Configuring_SetGID_Permissions.png)

![Testing Accounting Group Inheritance](img/Testing_Accounting_Group_Inheritance.png)

![Testing Accounting Employee Collaboration](img/Testing_Accounting_Employee_Collaboration.png)

![Testing IT Support Group Inheritance](img/Testing_IT_Support_Group_Inheritance.png)

![Testing IT Support Employee Collaboration](img/Testing_IT_Support_Employee_Collaboration.png)

![Correcting Existing File Group Ownership](img/Correcting_Existing_File_Group_Ownership.png)

I began by examining the ownership of the files created in the Accounting and IT Support directories during the previous step. Although employees could successfully create files within their respective departmental directories, newly created files were assigned to their primary groups rather than their department groups.

First, I ran the following commands to examine the existing file ownership:

```bash
sudo ls -l /srv/accounting
sudo ls -l /srv/itsupport
```

The output showed that `accounting_notes.txt` belonged to the `accounting01` group, while `support_notes.txt` belonged to the `itsupport01` group. This could create problems when employees within the same department need to collaborate on shared files.

To address this, I enabled the SetGID special permission on both departmental directories:

```bash
sudo chmod g+s /srv/accounting
sudo chmod g+s /srv/itsupport
```

- **`chmod g+s`** – Enables the Set Group ID (SetGID) special permission. When applied to a directory, newly created files and subdirectories automatically inherit the group ownership of their parent directory instead of the primary group of the user who created them.

I then verified that SetGID was successfully applied:

```bash
ls -ld /srv/accounting
ls -ld /srv/itsupport
```

Both directories displayed the permissions `drwxrws---`, which confirmed that SetGID was enabled. The `s` in the group execute permission position indicates that SetGID is active and group execute permission is enabled.

The numeric equivalent of these permissions is `2770`, where the leading `2` represents SetGID.

Next, I switched to the `accounting01` user account to test whether newly created files and directories would inherit the correct group ownership:

```bash
su - accounting01
whoami
groups
cd /srv/accounting
touch accounting_shared.txt
mkdir monthly_reports
ls -l
```

The output confirmed that both `accounting_shared.txt` and `monthly_reports` automatically inherited the `accounting` group. The newly created `monthly_reports` directory also inherited the SetGID permission from its parent directory.

Unlike the previously created `accounting_notes.txt` file, the new resources were assigned to the departmental group without requiring manual changes to their ownership.

I then added sample content to the shared file:

```bash
echo "Shared Accounting Department Records" > accounting_shared.txt
cat accounting_shared.txt
exit
```

To verify that another employee within the Accounting department could collaborate on the same file, I switched to the `accounting02` user account:

```bash
su - accounting02
whoami
groups
cd /srv/accounting
cat accounting_shared.txt
echo "Records Reviewed by Accounting02" >> accounting_shared.txt
cat accounting_shared.txt
ls -l
exit
```

The `accounting02` account successfully read and modified the file created by `accounting01`. This was possible because both users belonged to the `accounting` group, and the file had group read and write permissions.

I then repeated the same process for the IT Support department by switching to the `itsupport01` user account:

```bash
su - itsupport01
whoami
groups
cd /srv/itsupport
touch support_shared.txt
mkdir resolved_tickets
ls -l
echo "Shared IT Support Department Records" > support_shared.txt
cat support_shared.txt
exit
```

The output confirmed that both `support_shared.txt` and `resolved_tickets` automatically inherited the `itsupport` group. The `resolved_tickets` directory also inherited the SetGID permission.

Next, I switched to the `itsupport02` user account to verify that another IT Support employee could access and modify the shared file:

```bash
su - itsupport02
whoami
groups
cd /srv/itsupport
cat support_shared.txt
echo "Records reviewed by itsupport02" >> support_shared.txt
cat support_shared.txt
ls -l
exit
```

The `itsupport02` account successfully read and appended additional content to the file created by `itsupport01`, confirming that group-based collaboration was working correctly within the IT Support department.

Finally, I returned to my administrator account and corrected the group ownership of the notes files created during the previous step. Since SetGID only affects newly created resources, it does not automatically change the ownership of existing files.

```bash
sudo chgrp accounting /srv/accounting/accounting_notes.txt
sudo chgrp itsupport /srv/itsupport/support_notes.txt
```

I then verified the final directory permissions and file ownership:

```bash
ls -ld /srv/accounting
ls -ld /srv/itsupport
sudo ls -l /srv/accounting
sudo ls -l /srv/itsupport
```

The output confirmed that both departmental directories retained their SetGID permissions and that all existing files and subdirectories belonged to their respective departmental groups.

This step helped me understand how SetGID simplifies group ownership management in shared Linux environments. Instead of manually assigning group ownership every time an employee creates a file or directory, SetGID automatically assigns the appropriate departmental group. Combined with appropriate file permissions, this allows employees within the same department to collaborate on shared resources while maintaining departmental access restrictions.

I also learned that SetGID controls group ownership inheritance rather than default read, write, and execute permissions. These permissions must still be managed separately.

### *Step 6 - Configuring Default Permissions Using Umask*

![Checking Current Umask](img/Checking_Current_Umask.png)

![Testing Restrictive Umask](img/Testing_Restrictive_Umask.png)

![Configuring Departmental Umask](img/Configuring_Departmental_Umask.png)

![Testing Umask Permissions](img/Testing_Umask_Permissions.png)

After configuring SetGID in the previous step, I wanted to examine how Linux assigns default permissions to newly created files and directories. Although SetGID ensures that new resources inherit the appropriate departmental group, it does not determine what permissions that group receives.

First, I examined the current umask of my `labadmin` account using the following commands:

```bash
umask
umask -S
```

- **`umask`** – Displays the current permission mask, which determines which permissions are removed when new files and directories are created.
- **`umask -S`** – Displays the permissions allowed by the current umask in symbolic format.

I initially entered `umask -s`, which returned an invalid option error because Linux command options are case-sensitive. I corrected the command by using an uppercase `-S`.

Next, I switched to the `accounting01` account and examined its current umask:

```bash
su - accounting01
whoami
umask
umask -S
```

Both accounts had a default umask of `0002`, which typically results in permissions of `664` for newly created files and `775` for newly created directories.

Linux normally uses `666` as the starting permissions for regular files and `777` for directories when using commands such as `touch` and `mkdir`. The umask removes permissions from these starting values.

To examine how a more restrictive umask affects newly created resources, I navigated to the Accounting directory and ran the following commands:

```bash
cd /srv/accounting
umask 0077
umask
touch private_test.txt
mkdir private_folder
ls -l
```

- **`umask 0077`** – Configures the current shell session to remove all default permissions for the group and others, allowing only the owner to access newly created resources through their standard permission bits.

The newly created resources displayed the following permissions:

- `private_test.txt` – `-rw-------`
- `private_folder` – `drwx--S---`

Although both resources inherited the `accounting` group through SetGID, the group did not receive any read, write, or execute permissions.

The uppercase `S` displayed in the directory permissions indicates that SetGID is enabled, but the group does not have execute permission.

Next, I configured a different umask that would allow departmental employees to collaborate while removing permissions for users outside the department:

```bash
umask 0007
umask
umask -S
touch department_test.txt
mkdir department_folder
ls -l
```

- **`umask 0007`** – Allows the owner and group to receive their normal default permissions while removing all permissions for others.

The newly created resources displayed the following permissions:

- `department_test.txt` – `-rw-rw----`
- `department_folder` – `drwxrws---`

Both resources inherited the `accounting` group, while their permissions allowed the owner and departmental group to access and modify them.

I then added sample content to the newly created file:

```bash
echo "Shared Accounting Department Information" > department_test.txt
cat department_test.txt
```

To verify that the permissions were functioning correctly, I returned to my administrator account and switched to the `accounting02` account:

```bash
exit
su - accounting02
whoami
groups
cd /srv/accounting
```

I first attempted to access the resources created using the restrictive umask of `0077`:

```bash
cat private_test.txt
cd private_folder
```

Both commands returned a `Permission denied` error. This confirmed that belonging to the same departmental group does not automatically grant access when the group has not been assigned the necessary permissions.

Next, I attempted to access and modify the resources created using the umask of `0007`:

```bash
cat department_test.txt
echo "Information reviewed by accounting02" >> department_test.txt
cat department_test.txt
cd department_folder
touch review.txt
ls -l
```

The `accounting02` user successfully read and modified the shared file, accessed the shared directory, and created a new file named `review.txt`.

The newly created `review.txt` file also inherited the `accounting` group, confirming that SetGID was inherited by the newly created subdirectory. However, the file received permissions of `664`, demonstrating that the umask configured in the `accounting01` session did not carry over to the `accounting02` session.

This step helped me understand the difference between group ownership inheritance and default permissions. By combining SetGID with an appropriate umask, administrators can simplify departmental collaboration while limiting unnecessary access to newly created resources.

The umask changes made during this step were temporary and applied only to the current shell session and its child processes. They did not permanently modify user account settings or change the permissions of existing resources.

### *Step 7 - Configuring Access Control Lists (ACLs)*

![Installing ACL and Checking Permissions](img/Installing_ACL.png)

![Testing Access Before ACL Configuration](img/Before_ACL_Configuration.png)

![Configuring User ACL Permissions](img/Configuring_ACL.png)

![Testing User ACL Permissions](img/Testing_ACL_Permissions.png)

![Testing Unauthorized User Access](img/Testing_Unauthorized_ACL_Access.png)

![Removing ACL Permissions](img/Removing_ACL_Permissions.png)

![Verifying ACL Removal](img/Verifying_ACL_Removal.png)

In this step, I configure Access Control Lists (ACLs) to grant an individual IT Support user temporary read-only access to an Accounting department file without modifying their existing group memberships or the ownership of the file.

I first install the ACL package using `sudo apt install acl`. Once installed, I use `sudo getfacl /srv/accounting` and `sudo getfacl /srv/accounting/financial_report.txt` to review the existing permissions of the Accounting directory and its financial report.

The `getfacl` command displays the Access Control List of a file or directory, including its ownership, standard permissions, and any additional ACL entries.

I then switch to the `itsupport01` user account and verify the current user and group memberships using `whoami` and `groups`. I attempt to read the Accounting department's `financial_report.txt` file and receive a **Permission denied** message, confirming that the user does not initially have access.

After returning to the `labadmin` account, I configure individual ACL permissions using the following commands:

- `sudo setfacl -m u:itsupport01:--x /srv/accounting`
- `sudo setfacl -m u:itsupport01:r-- /srv/accounting/financial_report.txt`

The `setfacl` command is used to configure Access Control Lists. The `-m` option modifies an ACL entry, while `u:itsupport01` specifies the individual user receiving the permissions.

The `--x` permission allows the user to traverse the Accounting directory without being able to list its contents, while `r--` grants read-only access to the financial report.

I then use `getfacl` again to verify that the additional ACL entries have been successfully applied.

Next, I switch back to the `itsupport01` account and attempt to read the financial report. This time, the user successfully reads the file. However, attempting to modify the file or list the contents of the Accounting directory results in a **Permission denied** message.

During testing, I also discover that the user can read `accounting_shared.txt` by specifying its full path. This occurs because the file's existing permissions allow other users to read it, and the newly configured directory traversal permission allows the user to reach the file.

I then switch to the `itsupport02` account and attempt to read the financial report. The user receives a **Permission denied** message, confirming that the additional ACL permissions were granted specifically to `itsupport01` rather than the entire IT Support group.

After completing the access tests, I return to the `labadmin` account and remove the temporary ACL entries using the following commands:

- `sudo setfacl -x u:itsupport01 /srv/accounting/financial_report.txt`
- `sudo setfacl -x u:itsupport01 /srv/accounting`

The `-x` option removes a specified ACL entry from a file or directory.

I use `getfacl` to verify that the individual user entries have been removed. Finally, I switch back to the `itsupport01` account and attempt to read the financial report once more. The user receives a **Permission denied** message, confirming that the temporary access has been successfully revoked.

This demonstrates how ACLs provide more granular access control than standard Linux permissions, allowing administrators to grant and revoke individual user permissions without modifying existing group memberships. It also demonstrates the importance of reviewing existing file permissions when granting directory traversal access.

### *Step 8 - Configuring Default Access Control Lists (ACLs)*

![Configuring Default ACLs](img/Configuring_Default_ACLS.png)

![Testing Default ACL Inheritance](img/Testing_Default_ACL_Inheritance.png)

![Testing Department Collaboration](img/Testing_Department_Collaboration.png)

![Testing Unauthorized Access](img/Testing_Unauthorized_ACL_Access.png)

![Verifying Default ACL Configuration](img/Verifying_Default_ACL_Configuration.png)

While logged in as `labadmin`, I first use the `getfacl` command to review the existing permissions of the `/srv/accounting` and `/srv/itsupport` directories. I then configure default ACLs for both departmental directories using the following commands:

- `sudo setfacl -d -m u::rwx,g::rwx,o::--- /srv/accounting`
- `sudo setfacl -d -m u::rwx,g::rwx,o::--- /srv/itsupport`

The `-d` option is used to configure default ACLs, which allow newly created files and directories to inherit permissions from their parent directory. The configuration grants permissions to the owner and owning group while restricting access to other users. I then use `getfacl` to verify that the default ACL entries were successfully applied to both directories.

Next, I switch to the `accounting01` user account, verify the current user and group memberships, and navigate to `/srv/accounting`. I temporarily change the umask value to `0077`, which would normally restrict newly created files and directories to the owner.

I then create a file named `acl_test.txt` and a directory named `acl_reports`. After adding sample text to the file, I use `ls -l` and `getfacl` to verify their permissions and ownership.

Despite the restrictive umask value, the newly created resources inherit permissions from the parent directory's default ACL:

- `acl_test.txt` receives read and write permissions for the owner and owning group (`660`).
- `acl_reports` receives read, write, and execute permissions for the owner and owning group, along with the inherited SGID bit (`2770`).

Both resources also inherit the `accounting` group ownership due to the SGID configuration established in Step 5. The newly created directory additionally inherits the default ACL, allowing future resources created within it to inherit the same permission configuration.

I then switch to the `accounting02` user account to test collaboration between department members. I successfully read the contents of `acl_test.txt` and append additional text to the file. I also navigate into the `acl_reports` directory and create a new file named `review.txt`.

Using `ls -l` and `getfacl`, I verify that `review.txt` inherits the appropriate group ownership and permissions, demonstrating that permission inheritance continues within newly created subdirectories.

Next, I switch to the `itsupport01` user account to test unauthorized access. I attempt to read `acl_test.txt` and navigate into the `acl_reports` directory. Both attempts return a `Permission denied` message, confirming that the IT Support user remains restricted from accessing these Accounting resources.

Finally, I return to the `labadmin` account and use `getfacl` to verify the final ACL configurations of both departmental directories and the newly created Accounting resources.

Default ACLs are useful in enterprise Linux environments because they allow administrators to automate permission inheritance, maintain consistent departmental access, and reduce the need to manually configure permissions whenever new files and directories are created. When combined with SGID, default ACLs help maintain group ownership and access permissions while supporting secure collaboration between authorized department members.

## **Challenges**

- Newly created departmental files initially inherited the employee's primary group instead of the department group. I addressed this by configuring SetGID on both departmental directories and correcting the ownership of existing files.

- Although SetGID successfully configured group ownership inheritance, restrictive umask values prevented employees within the same department from accessing newly created resources. I addressed this by configuring default ACLs to maintain consistent departmental permissions.

- During ACL testing, I discovered that granting directory traversal permissions to `itsupport01` also allowed the user to read `accounting_shared.txt` due to its existing `664` permissions. This highlighted the importance of reviewing existing file permissions when configuring ACLs to prevent unintended access.

## **What I Learned**

- How Linux evaluates file and directory permissions.
- The difference between user ownership, group ownership, and access permissions.
- How to implement department-based access restrictions.
- How directory read, write, and execute permissions differ from file permissions.
- How SetGID automates group ownership inheritance.
- How umask affects newly created files and directories.
- How ACLs provide granular permissions for individual users.
- How default ACLs take precedence over umask during file and directory creation.
- How to troubleshoot unintended access permissions.
- The importance of testing authorized and unauthorized access.

## **Next Steps**

- Managing software packages using APT.
- Installing, updating, and removing software.
- Managing Linux services using systemctl.
- Starting, stopping, restarting, and enabling services.
- Reviewing service status and system logs.
- Troubleshooting service-related issues.
