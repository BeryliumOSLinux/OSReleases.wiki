# Introduction

What makes BeryliumOS unique from Cub Linux and other Ubuntu distros is that it features a crosh inspired shell called brosh or BeryliumOS SHell.


## Goals
The main goal is to provide users an easy segue into the Linux shell prompt along with the following:

*    Provide a ChromeOS-like user experience on BeryliumOS: This involves mimicking the familiar look and feel of the ChromeOS shell, including simplicity, ease of use, and a focus on web-based applications.
*    Enhance user productivity: The shell should offer basic functionalities like managing network connections, displaying system information, and accessing specific applications readily, streamlining workflows.
*    Foster a beginner-friendly environment: The script should prioritize clarity, offering straightforward commands and informative prompts to guide users, especially those new to Linux environments.

Secondary Goals:

*   Introduce advanced functionalities cautiously: While prioritizing ease of use, the shell can offer optional commands with clear warnings and guidance for advanced users, such as system upgrades or network configuration with nmcli.
*    Maintain security awareness: When introducing advanced features, the script should consistently emphasize security risks and encourage responsible usage, potentially including reminders to update systems and implement proper authentication methods.
*    Promote responsible customization: The script can allow basic customization options, but it's crucial to advise users about potential risks and encourage them to consult appropriate resources before modifying core system configurations.

These goals aim to balance a user-friendly experience with responsible practices, ensuring that the brosh shell empowers users while promoting safe and effective interaction with the BeryliumOS environment.

## Commands
As of March 7, 2024, here are a list of commands available. (Note: This shell is in heavy development but currently gets the job done) 

** Basic Commands:

    help: Displays a list of available commands and their functionalities.
    exit: Exits the brosh shell.

** Informational Commands:

    ping <hostname>: Sends ping requests to a specified host.
    uptime: Displays system uptime.
    ipconfig: Retrieves network information using ifconfig.
    battery: Shows battery information using acpi (if available).
    chromium_version: Displays the Chromium version (if installed).
    brosh-info: Displays basic system information (similar to neofetch).

** Network Commands:

    wifi-config [OPTIONS] <SSID>: Connects to a Wi-Fi network (advanced users only, requires nmcli).
        -h, --help: Displays help for the wifi-config command.
        -s, --show: Lists available Wi-Fi networks.
        -p, --password: Provides password for the specified SSID (prompted if not provided).
** Advanced Commands (For experienced users only, use with caution):

    shell: Opens a full Bash shell (configurable through a configuration file).
    diag: Runs basic system diagnostics (limited information).
    restart: reboots your Berylium Device
    poweroff: poweroff your Berylium Device
    connectivity: Checks internet connection and displays status.
    memory_test: Simulates a memory test by displaying free and used memory information.
    bluetooth: Displays limited information about Bluetooth status and paired devices (if enabled).
    syslog: Displays a few recent entries from system logs.
    clear: Clears the terminal screen.

** Hidden Commands
    enable_shell and disable_shell: Allow enabling/disabling the shell command through a configuration file

## Enabling the shell prompt 

By default, the shell access from brosh is disabled for a few reasons:

* To make sure an average user doesn't enter potentially dangerous commands
* To obviouly emulate Chrome/ChromiumOS's nature
* And for new users who want to simply enter useful commands in a more easier way

To enable the shell, enter "enable_shell" in a new brosh window and the shell will be enabled. To disable the shell, enter "disable_shell".