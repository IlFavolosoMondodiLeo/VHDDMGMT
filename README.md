# VHDDMGMT

### Create and manage virtual drive letters in Windows

**Turn any folder into a drive. Simplify access to your files, organize your projects, and bring your directories closer to the way you work.**

VHDDMGMT is a lightweight Windows Batch utility designed to create, manage, and remove virtual drives using built-in Windows commands.

It provides an intuitive menu-driven interface for the `SUBST` command, making virtual drive management accessible without having to remember command-line syntax.

<p align="center">
  <img src="https://ilfavolosomondodileo.wordpress.com/wp-content/uploads/2025/07/screenshot-2025-07-11-135713.png?w=1024" alt="VHDDMGMT main menu" width="100%">
</p>

---

## Table of Contents

- [Overview](#overview)
- [How It Works](#how-it-works)
- [Features](#features)
- [Download](#download)
- [System Requirements](#system-requirements)
- [Getting Started](#getting-started)
- [Creating a Virtual Drive](#creating-a-virtual-drive)
- [Managing Virtual Drives](#managing-virtual-drives)
  - [Remove a Virtual Drive](#remove-a-virtual-drive)
  - [List Existing Virtual Drives](#list-existing-virtual-drives)
  - [Remove All Virtual Drives](#remove-all-virtual-drives)
  - [Manage Startup Entries](#manage-startup-entries)
  - [About VHDDMGMT](#about-vhddmgmt)
  - [Exit the Application](#exit-the-application)
- [Understanding Virtual Drives](#understanding-virtual-drives)
- [Practical Applications](#practical-applications)
- [Using VHDDMGMT with DOSBox](#using-vhddmgmt-with-dosbox)
- [Important Notes and Limitations](#important-notes-and-limitations)
- [Troubleshooting](#troubleshooting)
- [Technical Information](#technical-information)
- [License](#license)
- [Credits](#credits)

---

## Overview

A virtual drive is a convenient way to access a folder through a drive letter.

For example, imagine that you frequently work with a directory located at:

```text
C:\Users\YourName\Documents\Projects\MyApplication
```

Instead of navigating through several directories every time, you can assign that folder a virtual drive letter:

```text
P:\
```

From that moment, you can access the folder directly through `P:` using File Explorer, Command Prompt, or compatible applications.

The virtual drive behaves like a drive from the user's perspective, while the actual files remain stored in the original folder.

VHDDMGMT automates this process and provides additional management features, including automatic recreation of virtual drives when Windows starts.

## How It Works

VHDDMGMT is based on the Windows `SUBST` command.

This command associates a drive letter with a directory path.

For example:

```bat
SUBST P: "C:\Users\YourName\Documents\Projects\MyApplication"
```

Windows will then make the specified folder accessible through drive `P:`.

To remove the virtual drive:

```bat
SUBST P: /D
```

To display the virtual drives currently created through `SUBST`:

```bat
SUBST
```

VHDDMGMT wraps these commands in a menu-driven Batch application, allowing you to perform these operations without manually entering the commands.

**Important:** VHDDMGMT does not create a physical disk, a VHD file, a separate partition, or additional storage capacity. It creates a drive-letter mapping to an existing folder. The actual storage space remains on the physical drive containing that folder.

---

## Features

| Feature | Description |
|---|---|
| Create virtual drives | Assign an available drive letter to a folder. |
| Local folders | Create virtual drives pointing to folders on local storage. |
| Network folders | Enter a network folder path as the target location. |
| Automatic startup | Recreate selected virtual drives when Windows starts. |
| Remove virtual drives | Remove an existing virtual drive. |
| List virtual drives | Display the mappings detected through `SUBST`. |
| Remove all virtual drives | Remove detected virtual drives and their associated startup entries. |
| Startup management | Open the Windows Startup folder to manage startup scripts manually. |
| Drive-letter selection | Use TAB to select an available drive letter. |
| Folder autocomplete | Use TAB to cycle through matching local folder paths. |
| Standalone application | No conventional installation process is required. |

---

## Download

<p align="center">
  <a href="https://github.com/IlFavolosoMondodiLeo/VHDDMGMT">
    <img src="https://img.shields.io/badge/GitHub-Download%20VHDDMGMT-181717?style=for-the-badge&logo=github" alt="Download VHDDMGMT from GitHub">
  </a>
</p>

**Project repository:**  
https://github.com/IlFavolosoMondodiLeo/VHDDMGMT

To download the project:

1. Open the GitHub repository.
2. Select **Code**.
3. Choose **Download ZIP**.
4. Extract the downloaded archive.
5. Locate `VHDDMGMT.BAT`.

Alternatively, clone the repository:

```bash
git clone https://github.com/IlFavolosoMondodiLeo/VHDDMGMT.git
```

The application is distributed as a Windows Batch script.

### Original package information

| Property | Value |
|---|---|
| Application | VHDDMGMT |
| Version | 1.0 |
| Language | English |
| Main file | `VHDDMGMT.BAT` |
| Original archive | `VHDDMGMT.zip` |
| Original archive size | 2,297 bytes |
| MD5 | `7df98be132dbbd641b073ce3ec3d9699` |

The MD5 value refers to the original ZIP archive described in the project documentation.

---

## System Requirements

VHDDMGMT is designed for Microsoft Windows.

| Requirement | Details |
|---|---|
| Operating system | Microsoft Windows |
| Command interpreter | Windows Command Prompt (`cmd.exe`) |
| Main dependency | `C:\Windows\System32\subst.exe` |
| Application type | Windows Batch |
| Installation | Not required |

The application uses commands and utilities included with Windows.

No additional third-party software is required for its basic operation.

---

## Getting Started

### 1. Extract the application

Extract the downloaded archive into a directory of your choice.

For example:

```text
C:\VHDDMGMT\
```

### 2. Start the application

Double-click:

```text
VHDDMGMT.BAT
```

The main menu will appear.

### 3. Navigate through the menu

VHDDMGMT provides seven menu options:

| Option | Function |
|---|---|
| `1` | Create a new virtual drive |
| `2` | Remove an existing virtual drive |
| `3` | Display existing virtual drives |
| `4` | Remove all virtual drives |
| `5` | Open the Windows Startup folder |
| `6` | Display application information |
| `7` | Exit the application |

Enter the desired option and press `ENTER`.

### Using the TAB key

The `TAB` key is particularly useful when entering values.

Depending on the current input field, it allows you to cycle through available options or matching folder paths.

For example, if the following directories exist:

```text
C:\TEMP
C:\TEST
```

Enter:

```text
C:\TE
```

Press `TAB` to cycle through the matching directories.

Press `ENTER` to confirm the selected value.

The TAB key can also be used to select available drive letters and startup options.

---

## Creating a Virtual Drive

<sup>Menu option: 1</sup>

This function allows you to associate a drive letter with a local or network folder.

### Step 1 — Select the creation option

From the main menu, enter:

```text
1
```

### Step 2 — Specify the target folder

VHDDMGMT will ask you to enter the folder path.

For example:

```text
C:\TEST
```

You can also specify a network folder:

```text
\\SERVER\SOFTWARE
```

The application can create the specified directory if it does not already exist. For network locations, this depends on the permissions available to the current user and the ability to access the remote location.

Use the TAB key to autocomplete local folder paths.

<details>
<summary>Example: entering a local folder</summary>

<p align="center">
  <img src="https://ilfavolosomondodileo.wordpress.com/wp-content/uploads/2025/07/screenshot-2025-07-11-151654.png?w=1024" alt="VHDDMGMT virtual drive creation example" width="100%">
</p>

The example uses:

```text
FOLDER     C:\TEST
```

</details>

### Step 3 — Choose a drive letter

The application will ask you to specify the drive letter.

For example:

```text
L
```

Use `TAB` to cycle through available drive letters.

VHDDMGMT checks which letters are already in use and excludes those associated with existing drives and network mappings.

Choose the desired letter and press `ENTER`.

### Step 4 — Configure automatic startup

The final parameter determines whether the virtual drive should be recreated automatically when Windows starts.

You can choose:

| Value | Behaviour |
|---|---|
| `YES` | Recreate the virtual drive automatically at Windows startup. |
| `NO` | Create the virtual drive only for the current session. |

Use `TAB` to switch between the available options.

### Step 5 — Confirm the operation

Press `ENTER` to confirm the configuration.

VHDDMGMT will create the virtual drive and automatically open it in File Explorer.

<details>
<summary>Example: virtual drive configuration</summary>

<p align="center">
  <img src="https://ilfavolosomondodileo.wordpress.com/wp-content/uploads/2025/07/screenshot-2025-07-11-151654.png?w=1024" alt="VHDDMGMT creation configuration" width="100%">
</p>

Example configuration:

```text
FOLDER     C:\TEST
DRIVE      L
STARTUP    YES
```

The resulting virtual drive will be:

```text
L:\
```

and will point to:

```text
C:\TEST
```

</details>

### What happens when YES is selected?

When automatic startup is enabled, VHDDMGMT creates a Batch file for the selected drive letter.

For example:

```text
VHDDMGMT - L.BAT
```

The file is placed in the current user's Windows Startup folder:

```text
%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup
```

Windows will execute this script during the user's next login, recreating the virtual drive if it is not already present.

If you select `NO`, no startup script is created.

**The files are never moved or copied by the creation of a virtual drive.** The virtual drive simply provides another way to access the original folder.

---

## Managing Virtual Drives

VHDDMGMT includes several functions for managing existing virtual drives.

### Remove a Virtual Drive

<sup>Menu option: 2</sup>

This function removes a previously created virtual drive.

1. Select option `2`.
2. Use `TAB` to choose the drive letter.
3. Press `ENTER` to confirm.

VHDDMGMT will remove the selected drive mapping.

If the drive was configured to start automatically, its associated Batch file will also be removed from the Startup folder.

<p align="center">
  <img src="https://ilfavolosomondodileo.wordpress.com/wp-content/uploads/2025/07/screenshot-2025-07-11-164258.png?w=1024" alt="Removing a virtual drive with VHDDMGMT" width="100%">
</p>

A successful operation displays:

```text
VIRTUAL HARD DISK DRIVE SUCCESSFULLY REMOVED
```

Removing a virtual drive does not delete the original folder or its contents.

### List Existing Virtual Drives

<sup>Menu option: 3</sup>

This function displays the virtual drives detected through the Windows `SUBST` command.

Select option:

```text
3
```

For example, if drive `L:` points to `C:\TEST`, the output will look like this:

```text
L:\: => C:\TEST
```

<p align="center">
  <img src="https://ilfavolosomondodileo.wordpress.com/wp-content/uploads/2025/07/screenshot-2025-07-11-164339.png?w=1024" alt="List of virtual drives detected by VHDDMGMT" width="100%">
</p>

If no virtual drives are detected, the application displays:

```text
NO VIRTUAL HARD DISK DRIVE DETECTED
```

VHDDMGMT can also manage virtual drives created by other applications, provided they were created using `SUBST`.

### Remove All Virtual Drives

<sup>Menu option: 4</sup>

This function allows you to remove all virtual drives detected by the application in a single operation.

It is particularly useful when you want to clean up multiple mappings without removing them individually.

Select option:

```text
4
```

VHDDMGMT will:

- Remove the detected virtual drive mappings.
- Remove the associated startup scripts.
- Prevent those startup scripts from recreating the removed mappings.

<p align="center">
  <img src="https://ilfavolosomondodileo.wordpress.com/wp-content/uploads/2025/07/screenshot-2025-07-30-100719.png?w=1024" alt="Removing all virtual drives with VHDDMGMT" width="100%">
</p>

The application displays a message for each startup entry removed.

At the end of the operation, it displays:

```text
ANY PREVIOUSLY CREATED VIRTUAL HARD DISK DRIVES HAVE BEEN DELETED
```

**Important:** This operation is intended to clean up the virtual drives detected by the application, not just a single selected mapping. Review your existing `SUBST` mappings before using it.

### Manage Startup Entries

<sup>Menu option: 5</sup>

VHDDMGMT allows you to open the Windows Startup folder to manage virtual drive startup scripts manually.

Select option:

```text
5
```

The following folder will open:

```text
%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup
```

Each automatically recreated virtual drive has its own Batch file.

For example:

| Virtual drive | Startup file |
|---|---|
| `L:` | `VHDDMGMT - L.BAT` |
| `Z:` | `VHDDMGMT - Z.BAT` |

To prevent a specific virtual drive from being recreated automatically, delete its corresponding Batch file from the Startup folder.

This operation does not remove a currently active virtual drive. It only removes its automatic startup configuration.

If the startup script is executed manually while its virtual drive already exists, it will report that the drive letter is already in use.

### About VHDDMGMT

<sup>Menu option: 6</sup>

Select option:

```text
6
```

This function displays information about the application, including its title, version, author, and website.

<p align="center">
  <img src="https://ilfavolosomondodileo.wordpress.com/wp-content/uploads/2025/07/screenshot-2025-07-11-164433.png?w=1024" alt="VHDDMGMT About screen" width="100%">
</p>

### Exit the Application

<sup>Menu option: 7</sup>

To close VHDDMGMT, select:

```text
7
```

This is the recommended way to terminate the application.

VHDDMGMT creates temporary working directories while it is running. The exit function performs the application's cleanup operations and removes most of these temporary directories.

Avoid closing the Command Prompt window directly or terminating the script with `CTRL+C` or `ALT+F4`.

---

## Understanding Virtual Drives

It is important to understand what a virtual drive created by VHDDMGMT actually represents.

Consider the following example:

```text
Physical drive: C:
Folder:         C:\TEST
Virtual drive:  L:
```

The relationship is:

```text
L:\  ───────────────►  C:\TEST
```

The virtual drive is simply an alternative access path to the same directory.

### Physical drives vs. virtual drives

| Property | Physical drive | VHDDMGMT virtual drive |
|---|---|---|
| Physical storage device | Yes | No |
| Independent storage capacity | Yes | No |
| Own partition | Possible | No |
| Independent file system | Yes | No |
| Drive letter | Yes | Yes |
| Access to files | Direct | Through the mapped folder |
| Data stored independently | Yes | No |

The virtual drive inherits the volume information displayed by Windows from the underlying storage location.

For example, if `L:` points to `C:\TEST`, the available capacity shown for the virtual drive is related to the physical volume containing `C:\TEST`.

The virtual drive does not reserve additional storage space.

### SUBST vs. NET USE

Windows offers different ways to associate drive letters with locations.

Two important commands are:

- `SUBST`: associates a drive letter with a local directory path.
- `NET USE`: connects a drive letter to a shared network resource.

Although both can make a location accessible through a drive letter, they create different types of mappings.

VHDDMGMT is primarily built around `SUBST`.

A drive created through `NET USE` is not the same type of mapping and cannot be managed as though it were a `SUBST` drive.

---

## Practical Applications

Virtual drives can be useful in several everyday situations.

### 1. Simplify access to deeply nested folders

If you frequently work with a directory buried inside several levels of subfolders, assigning it a drive letter can make navigation much easier.

For example:

```text
C:\Users\YourName\Documents\Development\Projects\MyApplication
```

can become:

```text
P:\
```

This is particularly convenient when working with applications that require a short and predictable path.

### 2. Organize development projects

You can assign a dedicated drive letter to the main directory of a software project.

For example:

```text
P:\  →  C:\Development\MyProject
```

This provides a consistent access path for scripts, development tools, and command-line operations.

### 3. Organize backup destinations

A virtual drive can provide a shorter destination path for backup software or scripts.

For example:

```text
B:\  →  D:\Backups\Computer01
```

The backup files will still be stored in the original directory.

### 4. Simulate a CD/DVD drive

You can copy the contents of an optical disc into a folder and associate that folder with the drive letter `D:`.

For example:

```text
D:\  →  C:\VirtualDiscs\Game01
```

Windows will expose the folder through drive `D:`.

This can be useful with applications that only require access to files through a drive letter.

However, a `SUBST` drive is not a real optical drive and does not emulate optical-disc hardware or all CD/DVD features. Some applications may detect this difference.

### 5. Simulate a floppy disk drive

The same concept can be applied to legacy floppy-based software.

By assigning a folder to drive `A:` or `B:`, you can make its contents accessible through a traditional floppy drive letter.

For example:

```text
A:\  →  C:\VirtualFloppy
```

This can be useful for certain legacy applications and MS-DOS environments, although software that requires actual floppy hardware or low-level disk access will need dedicated emulation software.

### 6. Work with legacy software and games

Some older programs and games expect files to be available through specific drive letters.

VHDDMGMT can help recreate these paths without requiring the original directory structure.

This is particularly interesting when working with older MS-DOS applications and games.

---

## Using VHDDMGMT with DOSBox

VHDDMGMT creates virtual drives that are visible to Windows.

DOSBox, however, manages its own drive mappings. A drive created through `SUBST` is not automatically registered as a DOSBox drive.

You can make DOSBox access the same folder by mounting the virtual drive inside DOSBox.

### Example scenario

Suppose you create the following virtual drive using VHDDMGMT:

```text
A:\  →  C:\TEST
```

Start DOSBox and enter:

```text
MOUNT A A:\
```

DOSBox will now associate its own `A:` drive with the Windows path `A:\`.

The resulting relationship is:

```text
DOSBox A:
    |
    v
Windows A:
    |
    v
C:\TEST
```

You can now access the files stored in `C:\TEST` from within DOSBox.

### Display the mounted drives

Enter:

```text
MOUNT
```

DOSBox will display its currently mounted drives.

### Access the virtual drive

Enter:

```text
A:
```

To display its contents:

```text
DIR
```

Alternatively:

```text
DIR A:\
```

### Run an application

If the folder contains an executable called `FIRE.EXE`, you can launch it by entering:

```text
FIRE.EXE
```

This approach makes it possible to use the same directory through Windows and DOSBox.

### Important DOSBox considerations

DOSBox does not automatically detect virtual drives created by other Windows applications.

You must explicitly mount the desired drive inside DOSBox.

Also, if you add files to the target directory after mounting it, the DOSBox session may not immediately reflect the expected contents in every situation. If the files are not visible, close and restart DOSBox and mount the drive again.

---

## Important Notes and Limitations

### Virtual drives are not physical disks

VHDDMGMT does not create VHD, VHDX, ISO, or disk-image files.

It only creates drive-letter mappings to folders.

### No independent storage capacity

A virtual drive does not have its own capacity. It uses the storage space available on the physical volume containing the target folder.

### Removing a virtual drive does not delete files

Removing a mapping only removes the association between the drive letter and the folder.

The original directory and its contents remain untouched.

### Existing drive letters cannot be reused

A drive letter already assigned to a physical drive, removable device, or network mapping cannot be selected as an available letter.

### Virtual drives are session-dependent

A virtual drive created without automatic startup configuration is available for the current session only.

To recreate it after logging in again, enable the startup option when creating the drive.

### Startup configuration

Automatic recreation is implemented through individual Batch files placed in the current user's Startup folder.

These scripts are executed when the user logs in.

### Virtual drive modification

VHDDMGMT does not include a dedicated function for editing an existing virtual drive.

If you need to change its target folder, drive letter, or startup behaviour:

1. Remove the existing virtual drive.
2. Create it again using the desired settings.

### Network folders

VHDDMGMT accepts network folder paths, but successful access depends on network availability and the current user's permissions.

Network drive mappings created through `NET USE` are different from `SUBST` mappings and should not be treated as interchangeable.

### Application termination

Always use menu option `7` to exit VHDDMGMT correctly.

---

## Troubleshooting

### The selected drive letter is unavailable

**Possible cause:** The drive letter is already assigned to another device or mapping.

**Solution:** Select another available drive letter using `TAB`.

### The virtual drive is not visible after restarting Windows

**Possible cause:** Automatic startup was not enabled.

**Solution:** Recreate the virtual drive and select:

```text
YES
```

when asked whether it should be recreated at startup.

Alternatively, check whether the corresponding Batch file is present in the Windows Startup folder.

### The virtual drive is not created

**Possible causes:**

- The selected drive letter is already in use.
- The target folder cannot be accessed.
- The network location is unavailable.
- The current user does not have sufficient permissions.

**Solution:** Verify the folder path, drive-letter availability, and access permissions.

### The virtual drive is not visible in DOSBox

**Possible cause:** DOSBox does not automatically recognize Windows `SUBST` mappings.

**Solution:** Mount the virtual drive explicitly:

```text
MOUNT A A:\
```

Replace `A:` with the drive letter you actually created.

### The virtual drive cannot be modified

**Possible cause:** VHDDMGMT does not provide an edit function.

**Solution:** Remove the existing mapping and create a new one with the required configuration.

### Temporary directories remain after closing the application

**Possible cause:** VHDDMGMT was terminated without using its built-in exit function.

**Solution:** Restart the application and use menu option `7` to perform the normal cleanup procedure.

---

## Technical Information

### Application architecture

VHDDMGMT is a Windows Batch application built around native Windows command-line utilities.

Its main dependency is:

```text
C:\Windows\System32\subst.exe
```

The application uses temporary working directories while running:

| Directory | Purpose |
|---|---|
| `COMMAND` | Stores files used to handle menu selections. |
| `DRIVE` | Supports the selection of available drive letters. |
| `STARTUP` | Supports the selection of startup options. |
| `TEMP` | Stores temporary startup Batch files before deployment. |
| `VHDD` | Tracks virtual drives managed by the application. |

Most temporary directories are removed when the application is terminated using menu option `7`.

### Startup script example

When automatic startup is enabled for drive `L:`, VHDDMGMT generates a Batch file similar to:

```bat
@ECHO OFF

TITLE VHDDMGMT L

COLOR 0A

CLS

SET DRIVE=L

IF NOT EXIST L: ( SUBST L: "C:\TEST" && GOTO EXIT ) ELSE GOTO ERROR

:ERROR

ECHO ERROR

ECHO.

ECHO DRIVE L ALREADY EXIST

PAUSE > NUL

:EXIT

EXIT
```

This script checks whether the drive letter is already present before attempting to create the mapping.

If it is already in use, the script reports an error instead of attempting to overwrite it.

---

## License

VHDDMGMT © 2025 by Leonardo Pumo is licensed under the **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License (CC BY-NC-SA 4.0)**.

You may share and adapt the material under the terms of this license, provided that appropriate credit is given, the material is not used commercially, and adaptations are distributed under the same license.

Full license text:

https://creativecommons.org/licenses/by-nc-sa/4.0/

---

## Credits

**Author:** Leonardo Pumo  
**Project:** Il Favoloso Mondo di Leo  
**Version:** 1.0  
**Language:** English

- [GitHub Repository](https://github.com/IlFavolosoMondodiLeo/VHDDMGMT)
- [Original article and tutorial](https://ilfavolosomondodileo.wordpress.com/2025/08/02/come-creare-un-unita-virtuale-con-vhddmgmt/)

---

<p align="center">
  <strong>VHDDMGMT</strong><br>
  <em>Give your folders a drive letter.</em>
</p>
