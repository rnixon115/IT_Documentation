# Windows Updates, Feature Updates, Driver Updates, and Optional Updates

1. Quality Updates (Patch Tuesday Updates) – Released monthly with security and reliability fixes.
2. Feature Updates – Major updates introducing new functionality (e.g., Windows 10 to Windows 11 upgrades).
3. Driver and Firmware Updates – Updates for hardware components, sometimes included in Windows Update.
4. Optional Updates – Feature enhancements and non-security updates that require manual installation.

## Windows Users & Groups

- Administrator: An admin is a user with full control of the computer and folders. Note: Unless the operating system is Windows
- Users: Users can perform common tasks on a workstation by running applications, accessing a local printer, etc.
- Guest: A guest is a temporary profile that is created and deleted from signing in to the computer to signing off.

### Windows Permissions

| Permission | Description |
| :--------: | :---------: |
| Full Control | Allows complete access to the computer, files, and folders; modifying permissions; and taking ownership. |
| Modify | Allows reading, writing, and deleting files and folders, but not changing permissions. |
| Read & Execute | Allows the user to read a file and execute applications. |
| List Folder Contents | Displays files, folders, and subdirectories. |
| Read | Allows a user to get the content of a file or folder. |
| Write | Allows a user to create new files and edit existing ones. |

#### Steps to Reset a Password in Local Users and Groups Manager

1. Log in as an Admin.
2. Open Users and Groups Manager.

   - ![Users and Groups Manager](https://github.com/user-attachments/assets/b5a4db4f-9c39-4ce5-85ef-9dee1f3e8d4e)
3. Go to the "Users" folder.

   - ![Users folder](https://github.com/user-attachments/assets/16d543b1-66b9-4c14-aef1-fdcfe3f3078e)
4. Right-click on the user's name and select "Set Password".

   - ![Set Password option](https://github.com/user-attachments/assets/41782067-c286-464f-8d42-50d4be6f009b)
5. Click "Proceed" in the warning box.

#### Steps to Reset a Password in Active Directory

1. Open the Run box and type "dsa.msc".

   - ![Run box](https://github.com/user-attachments/assets/fafde53d-7183-4deb-88f8-43743f59349d)
2. Find the user's account by searching for the username.

   - ![User account search](https://github.com/user-attachments/assets/a988039d-a142-4cab-9240-cc7caa185d75)
3. Right-click the user's name and select Password.

   - ![Password option](https://github.com/user-attachments/assets/a0cc48e7-116d-49ba-a410-c3f25e98dff0)
4. Enter the password and confirm it.

   - ![Password entry](https://github.com/user-attachments/assets/b90c9c7a-42d6-43cc-8aa0-7fce76d98826)
5. Select **OK**.

   - ![OK confirmation](https://github.com/user-attachments/assets/69ccce23-7bb1-4d77-97c2-fe284d6721d2)

#### Steps to Unlock AD Account Lockouts

1. Open Active Directory & Users and Computers.
   - ![Active Directory Users and Computers](https://github.com/user-attachments/assets/cca8e8f1-5d18-4194-bf92-28849e76cb46)
2. Locate the account and sele

- Linux and macOS use Unix-style user, group, and permission models.
- Linux and macOS are descendants of Unix, which was created in 1969 at Bell Labs.
- Linux was developed by Linus Torvalds as a free alternative to Unix that anyone can modify.

### Linux & macOS Users & Groups

1. Linux and macOS permissions are based on Unix file permissions.

   - ![Unix file permissions](https://github.com/user-attachments/assets/f0a280d1-df52-4989-871f-71e6c06078c3)
2. Users, groups, and others can manipulate a file or directory when permissions are given.

| Octal Value | Users | Groups | Others |
| :---------: | :---: | :----: | :----: |
|     777     | rwx   | rwx    | rwx    |
|     755     | rwx   | r-x    | r-x    |
|     700     | rwx   | ---    | ---    |
|     666     | rw-   | rw-    | rw-    |
|     755     | rwx   | r-x    | r-x    |
|     644     | rw-   | r--    | r--    |
|     600     | rw-   | ---    | ---    |

#### macOS & Ubuntu Tips

1. Keychain is a security credential manager embedded in macOS.
2. GNOME Keyring is a security credential manager embedded in Ubuntu.
3. Signatures contain sample code used by viruses or malware.
4. Firmware provides the lowest-level functionality for a device.
5. Patches update systems to address common vulnerabilities from third-party companies.
6. Cron is a service that schedules a script, application, or command to run.

#### Virtualization

1. Virtualization allows a user to run a virtualized computer inside a host machine.

There are two types of virtualization: Type-1 Hypervisor and Type-2 Hypervisor.

- A Type-1 Hypervisor runs directly on bare metal or hardware. This allows multiple virtual machines to run on a machine without passing through the host OS.

  ![Type-1 hypervisor](https://github.com/user-attachments/assets/9c60a096-a5af-458c-b637-56b8af094362)

- A Type-2 Hypervisor runs on top of the host OS and acts as a guest platform. The guest can use resources, but the host OS controls which resources it can use.

  ![Type-2 hypervisor](https://github.com/user-attachments/assets/46da3c73-3cdd-4edd-8b4c-3f9659eeef08)
- A Type-1 Hypervisor runs on bare metal or hardware. This allows multiple instances to run on a machine without passing through the host operating system.

  ![Type-1 hypervisor](https://github.com/user-attachments/assets/9c60a096-a5af-458c-b637-56b8af094362)

- A Type-2 Hypervisor runs on top of the host operating system and acts as a guest platform. The guest can use resources, but only the host controls which resources it can use.

  ![Type-2 hypervisor](https://github.com/user-attachments/assets/46da3c76-3cdd-4edd-8b4c-3f9659eeef08)
