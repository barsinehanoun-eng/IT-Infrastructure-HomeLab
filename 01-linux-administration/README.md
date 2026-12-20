# Linux Administration – Fundamentals

## Overview

This section documents practical Linux administration exercises performed on Ubuntu 24.04 LTS.

## 1. User Management

Commands practiced:

```bash
whoami
id
sudo whoami
sudo adduser labuser
```

Topics:
- Identifying the current user.
- Understanding UID and GID.
- Creating Linux user accounts.
- Understanding root and sudo privileges.

## 2. Group Management

Commands practiced:

```bash
getent group it-support
sudo groupadd it-support
sudo usermod -aG it-support labuser
id labuser
```

Topics:
- Creating Linux groups.
- Adding users to supplementary groups.
- Understanding primary and supplementary groups.

## 3. File Ownership

The `chown` command changes the owner of a file.

Example:

```bash
sudo chown labuser filename
```

## 4. Group Ownership

The `chgrp` command changes the group ownership of a file.

Example:

```bash
sudo chgrp labuser filename
```

## 5. File Permissions

Commands practiced:

```bash
chmod 640 filename
ls -l filename
```

Permission value `640` means:
- Owner: Read and write.
- Group: Read only.
- Others: No permissions.

## Verification

File ownership, group ownership, and permissions were verified using:

```bash
ls -l filename
```

The exercises were performed and verified using a local test file that is not included in this repository.

## 6. Shared Directory and Access Control

Created a shared directory to simulate an IT support team environment.

Directory:
`01-linux-administration/it-support-share`

Configuration:
- Owner: root
- Group: it-support
- Permissions: 770
- Setgid: Enabled

Commands practiced:

```bash
sudo mkdir 01-linux-administration/it-support-share
sudo chgrp it-support 01-linux-administration/it-support-share
sudo chmod 770 01-linux-administration/it-support-share
sudo chmod g+s 01-linux-administration/it-support-share
```

## 7. Access Control Verification

Tested directory access using two user accounts:

- `labuser`: Member of the `it-support` group. Successfully accessed the directory.
- `schule`: Not a member of the `it-support` group. Access was denied.

Setgid verification:
- Confirmed that new files inherit the directory group `it-support`.
- Existing files retain their original group ownership.

## Project Status

In Progress – Linux user management, group management, file ownership, permissions, shared directories, and Setgid have been practiced and verified.
أربعة في القسم السادس
