# Backup-Sync (Official Repository - Arch Linux)

This is the official binary distribution repository for **Backup-Sync** for Arch Linux and derivative users.

**Note:** This repository contains only pre-compiled packages (`.pkg.tar.zst`). The source code of this application is proprietary and closed-source.

## What is Backup-Sync?
A robust backup and synchronization tool featuring integrity verification (protection against bitrot), intelligent trash management, and a user-friendly graphical interface.

## Installation

1. Edit the `pacman.conf` file (as root):

    ```bash
    sudo nano /etc/pacman.conf
    ```

2. Add the following lines to the end of the file:

    ```ini
    [backup-sync]
    SigLevel = Optional TrustAll
    Server = https://jaimex-code.github.io/backup-sync-releases/
    ```

3. Update the package list and install the application:

    ```bash
    sudo pacman -Syu
    sudo pacman -S backup-sync
    ```

## Updates
To update the application in the future, simply run the standard system update command:

    sudo pacman -Syu
