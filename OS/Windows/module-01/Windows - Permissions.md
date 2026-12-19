---
icon: LiLock
---
# Understanding File Permissions

**File permissions** control who can access files and directories and what actions they're allowed to perform. Operating systems such as Windows, Linux, and macOS use permissions to prevent unauthorized users from accessing or modifying information.

There are three basic permissions:

|Permission|Description|
|---|---|
|**Read**|Allows viewing a file's contents|
|**Write**|Allows modifying or writing data to a file|
|**Execute**|Allows running a file as a program or script|

On Windows, permissions are primarily managed through **Access Control Lists (ACLs)**, which define what individual users and groups are allowed to do.

# Viewing File Permissions

Let's imagine we have a file named `secret.yaml` containing sensitive information.

On Windows, we can inspect its permissions by right-clicking the file, selecting **Properties**, and opening the **Security** tab.

Here, Windows displays the users and groups that have access to the file, along with their assigned permissions.

Some common Windows permissions include:

|Permission|Description|
|---|---|
|**Read**|View the file's contents|
|**Write**|Modify or write data to the file|
|**Read & Execute**|Read the file and execute it if applicable|
|**Modify**|Read, write, and modify the file, including deleting it|
|**Full Control**|All standard permissions, including changing permissions and taking ownership|

For example, a file might allow its owner to modify its contents while other users can only read it.

> [!NOTE] Users and Groups  
> Windows assigns permissions to individual users and groups. For example, the `Users` group may have read access, while the `Administrators` group has broader permissions.
> 
> A user can receive permissions through multiple groups, and files commonly inherit permissions from their parent directories.

# Changing File Permissions

We can change file permissions directly through Windows.

1. Right-click `secret.yaml` and select **Properties**.
2. Open the **Security** tab.
3. Click **Edit** to modify permissions.
4. Select a user or group.
5. Choose which permissions to allow or deny.
6. Click **Apply** to save the changes.

For example, we might want only our Windows account to access a sensitive configuration file.

We can configure the file so that our account has the required permissions while removing unnecessary access for other users.

However, some permissions are inherited from the parent directory. We may need to review inheritance under **Security → Advanced** before changing them.

> [!IMPORTANT] Be Careful When Changing Permissions  
> Avoid removing access for system accounts or administrators without understanding the consequences.
> 
> Incorrect permissions can prevent applications or Windows services from accessing files they need.

---

# Understanding Read, Write, and Execute on Directories

Permissions also apply to directories, although their behavior differs slightly from ordinary files.

|Permission|Files|Directories|
|---|---|---|
|**Read**|View file contents|List directory contents|
|**Write**|Write or modify file contents|Create files and subdirectories|
|**Execute / Traverse**|Execute a program or script|Traverse the directory to access its contents|

Windows also provides additional permissions, such as **Delete**, **List Folder Contents**, and **Full Control**, allowing more precise control over files and directories.

For example, a user might be allowed to view files inside a directory without being allowed to modify or delete them.

---
# Inspecting Permissions with PowerShell

Besides using the graphical interface, we can inspect file permissions through PowerShell.

Open PowerShell inside the directory containing `secret.yaml` and run:

``` powershell
Get-Acl .\secret.yaml | Format-List
```

The `Get-Acl` command retrieves the file's **Access Control List**, including its owner and access rules.

We can also use the Windows command-line utility:

``` 
icacls .\secret.yaml
```

This displays the users and groups that have permissions on the file.

You may encounter permission abbreviations such as:

|Symbol|Meaning|
|---|---|
|`R`|Read|
|`W`|Write|
|`RX`|Read and Execute|
|`M`|Modify|
|`F`|Full Control|

> [!TIP]- Exploring File Permissions  
> Try inspecting a file and a directory using `icacls`.
> 
> ```
> icacls .\secret.yaml
> icacls .
> ```
> 
> Notice how different users and groups can have different permissions, and how some permissions are inherited from parent directories.

---
