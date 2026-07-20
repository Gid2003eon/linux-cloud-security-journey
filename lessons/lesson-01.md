# Lesson 1: Introduction to Linux and the Linux File System

## What is Linux?

Linux is an open-source operating system kernel. The kernel is the core component that manages communication between applications and computer hardware such as the CPU, memory, storage, and network devices.

A Linux distribution combines the Linux kernel with utilities, applications, package managers, and other components to create a complete operating system. Examples include Ubuntu, Debian, Fedora, and Amazon Linux.

## Why Linux Matters for Cloud Security Engineering

Linux is important for Cloud Security Engineering because a large amount of cloud infrastructure runs on Linux. Cloud servers, virtual machines, containers, Kubernetes nodes, and many security tools commonly use Linux.

Understanding Linux is important for security because a Cloud Security Engineer needs to understand system users, permissions, configuration files, logs, processes, networking, and system behavior.

## The Linux File System

Linux uses a unified filesystem that begins at the root directory:

/

The root directory is the top-level directory of the entire Linux filesystem. All other directories exist beneath it.

## Important Linux Directories

### /

The root directory and the top level of the entire Linux filesystem.

### /home

Contains the home directories of normal users.

For example:

/home/gideon

is the personal home directory of the user named gideon.

### /root

The personal home directory of the root administrative user.

It is different from the / directory.

### /etc

Contains system-wide configuration files. Examples include configuration related to users, SSH, networking, DNS, and the system hostname.

### /var

Contains data that changes frequently, such as logs, caches, databases, and other application data.

### /var/log

Contains system and application log files. These logs can be important when investigating system activity and potential security incidents.

### /tmp

Contains temporary files created by applications and users.

### /usr

Contains many system programs, libraries, documentation, and other shared resources.

### /proc

Provides virtual information about running processes and the Linux kernel.

## Commands Practiced

### pwd

Prints the current working directory.

```bash
pwd
```

### ls

Lists the contents of a directory.

```bash
ls
```

### ls -l

Displays directory contents in long listing format.

```bash
ls -l
```

This provides additional information such as permissions, ownership, file size, and modification time.

### ls -la

Lists directory contents in long format, including hidden files.

```bash
ls -la
```

### cd /

Moves to the root directory.

```bash
cd /
```

### cd ~

Moves to the current user's home directory.

```bash
cd ~
```

## Linux and Security

Linux uses users, groups, ownership, and permissions to control access to files and directories.

For example, my normal user account could not access:

/root

because the root user's home directory has restricted permissions.

This demonstrates an important Linux security principle: access is controlled based on identity and permissions.

## Reflection

Linux is important for my journey to becoming a Cloud Security Engineer because cloud infrastructure relies heavily on Linux systems. I need to understand how Linux filesystems, users, permissions, configurations, and logs work before I can properly secure cloud environments. The Linux filesystem is also a source of important security information. For example, configuration files in /etc and logs in /var/log can help security professionals understand how a system is configured and what activity has occurred. I have learned that the root directory / is different from the /root directory, which belongs to the root administrative user. I also learned that hidden files are not necessarily secure and that Linux permissions control what users can access. This lesson has given me the foundation for continuing my Cloud Security Engineering journey.
