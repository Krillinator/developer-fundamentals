---
icon: LiLock
---
# Understanding File Permissions

**File permissions** control who can access files and directories and what actions they're allowed to perform. Operating systems such as Linux and macOS use permissions to help prevent unauthorized users from reading, modifying, or executing files.

There are three basic permissions:

|Permission|Symbol|Description|
|---|---|---|
|**Read**|`r`|Allows reading a file's contents|
|**Write**|`w`|Allows modifying a file's contents|
|**Execute**|`x`|Allows running a file as a program or script|

These permissions are assigned to three categories of users:

|Category|Symbol|Description|
|---|---|---|
|**Owner**|`u`|The user who owns the file|
|**Group**|`g`|Users belonging to the file's assigned group|
|**Others**|`o`|Everyone else|

For example, on Linux and macOS, we can inspect a file's permissions using:

``` shell
ls -l secret.yaml
```

The output might look like this:

``` shell
-rw-r--r--  1 user  staff  150 secret.yaml
```

In this example, the owner can read and modify the file, while the group and others can only read it.

---

## Changing File Permissions

We can modify permissions using the `chmod` command.

For example, to restrict a sensitive file so that only its owner can read and modify it:

``` shell
chmod 600 secret.yaml
```

The number `600` represents the permissions assigned to the owner, group, and others.

|Number|Permission|
|---|---|
|`4`|Read|
|`2`|Write|
|`1`|Execute|
|`0`|No permissions|

These values can be added together. For example, `6` means read (`4`) + write (`2`), while `7` means read (`4`) + write (`2`) + execute (`1`).

Therefore, `600` means:

- **Owner:** Read and write (`6`)
- **Group:** No permissions (`0`)
- **Others:** No permissions (`0`)

We can verify the changes using:

``` shell
ls -l secret.yaml
```

The permissions should now appear as:

``` shell
-rw-------  1 user  staff  150 secret.yaml
```

> [!NOTE] What About Directories?  
> Permissions work slightly differently for directories.
> 
> - **Read (**`**r**`**):** Allows listing directory entries.
>     
> - **Write (**`**w**`**):** Allows creating, deleting, or renaming entries when combined with execute permission.
>     
> - **Execute (**`**x**`**):** Allows accessing entries inside the directory when their names are known.
>     
> 
> For example, `chmod 700 my-directory` gives only the owner read, write, and execute permissions on that directory.

---

## Understanding Permission Numbers (0400, 0600, 0644)

You might have noticed that file permissions are sometimes written as `600`, `0644`, or `0400`.

These numbers represent the same permissions we see when running `ls -l`, but in a shorter format called **octal notation**.

Each of the final three digits represents a category of users: `0400`
* 0 - Octal Prefix (first)
* 4 - Owner
* 0 - Group
* 0 - Others

Each permission has a numeric value:

|Permission|Value|
|---|---|
|Read (`r`)|4|
|Write (`w`)|2|
|Execute (`x`)|1|
|No permissions (`-`)|0|

We add these values together to determine which permissions are granted.
For example, `6` means read (`4`) + write (`2`).

Comparison:

|Octal|Symbolic|Meaning|
|---|---|---|
|`0400`|`r--------`|Only the owner can read|
|`0600`|`rw-------`|Only the owner can read and write|
|`0644`|`rw-r--r--`|Owner can read/write; everyone else can read|
|`0755`|`rwxr-xr-x`|Owner has full access; others can read/execute|
|`0777`|`rwxrwxrwx`|Everyone has read, write, and execute permissions|

For example, consider `0644`:

``` text
Owner:   6 = 4 + 2 = Read + Write
Group:   4 = Read
Others:  4 = Read
```

This is why `0644` appears as `rw-r--r--` when inspecting a file.

> [!IMPORTANT]- Why Is 0400 More Restrictive?  
> With `0644`, the owner, group members, and other users can read the API key.
> 
> With `0400`, only the file's owner can read it through normal file permissions.
> 
> This follows the **principle of least privilege**, where users and processes receive only the permissions they need. However, `0400` isn't automatically the best setting for every application.
> 
> If an application runs as a non-root user, we must configure ownership or permissions appropriately. Otherwise, the application may receive a `PermissionError`.
> 
> Also, privileged processes and users with sufficient Kubernetes permissions may still be able to access the Secret.

When inspecting our mounted Kubernetes Secret using:

``` shell
kubectl exec deployment/app-two -- ls -la /app/secrets
```

We might see:

``` text
lrwxrwxrwx ... API_KEY -> ..data/API_KEY
```

The first character, `l`, indicates a **symbolic link**, which is similar to a shortcut pointing to another file.

Kubernetes uses these links to manage mounted Secret files and their updates.

The `rwxrwxrwx` permissions shown here belong to the symbolic link, not necessarily the actual API key file. On Linux, symbolic link permission bits are generally ignored when accessing their targets.

To inspect the real file permissions, use uppercase `-L`:

``` shell
kubectl exec deployment/app-two -- ls -lL /app/secrets/API_KEY
```

|Command|Purpose|
|---|---|
|`ls -l`|Show detailed file information|
|`ls -la`|Include hidden files and symbolic links|
|`ls -lL`|Follow symbolic links and inspect their targets|
|`ls -laL`|Combine all three options|

> [!NOTE]- Why Does Kubernetes Use Symbolic Links?  
> Kubernetes stores mounted Secret data in internal directories and provides symbolic links pointing to the files.
> 
> When a Secret changes, Kubernetes can update the underlying files and redirect the links while keeping the application-facing path unchanged.
> 
> For example, our application can continue reading `/app/secrets/API_KEY` even after Kubernetes updates the mounted Secret.
> 
> These updates aren't necessarily immediate, and applications must read the file again to obtain its new contents.

---

# Viewing Users, Groups, and Permissions

Linux and macOS organize file permissions around **users** and **groups**. Each file has an owner and an assigned group, which help determine who can read, write, or execute it.

Let's explore how to inspect users, their group memberships, and the permissions assigned to files.

**Viewing Users**
To see which user you're currently logged in as, run:

``` shell
whoami
```

To display more information about your account, use:

``` shell
id
```

This displays the user ID (`uid`), primary group ID (`gid`), and the groups you belong to.

It's also possible to list the user accounts registered on the system.

**Linux:**

```
getent passwd
```

**macOS:**

```
dscl . -list /Users
```

> [!NOTE] System Users  
> Not every account belongs to a person. Operating systems also create accounts for background services and system processes.


**Viewing Groups**
Groups allow multiple users to share access to files and directories.

To see which groups your current user belongs to:

``` shell
groups
```

To inspect another user's groups:

``` shell
id username
```

Replace `username` with an existing account name.

For example, if a file belongs to the `developers` group, members of that group may receive the permissions assigned to it.

**Viewing File Permissions**
We can inspect a file's owner, group, and permissions using:

``` shell
ls -l secret.yaml
```

Example output:

``` shell
-rw-r-----  1 john developers 150 secret.yaml
```

In this example, `john` can read and modify the file, members of the `developers` group can read it, and everyone else has no permissions through the basic permission bits.

**Viewing Advanced Permissions**
Both Linux and macOS also support **Access Control Lists (ACLs)**, which allow more detailed permissions for individual users and groups.

On Linux:

``` shell
getfacl secret.yaml
```

On macOS:

``` shell
ls -le secret.yaml
```

These commands help us identify additional access rules that may not be visible through the basic `ls -l` output.

> [!IMPORTANT] Understanding Effective Permissions  
> A user's access depends on file ownership, group membership, permissions, and any additional ACL rules. Directory permissions and other operating system security controls may also affect access.
> 
> Having no permissions in the basic permission string doesn't necessarily mean that a privileged system administrator cannot access the file.