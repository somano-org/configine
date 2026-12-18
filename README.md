# Configine Script

- a collection of scripts for administration, and configuring.

## The components of configine:


#### Configine packages:

- a script that the user prompts into a package name, it searches for it in the installed package managers in flatpak and zypper.

- `conf pkg plus <package>` installs packages
- `conf pkg minus <package>` deletes packages (if detected more than 1 instance, it gives the option to delete a specific one or all)
- `conf pkg update` updates the whole system
- `conf pkg upgrade` upgrades the whole system to a higher snapshot
- `conf pkg sideload <file path>` detects the file type and uses the correct package manager for it


#### Configine diagnostic:

- a script that runs diagnostic tools such as checking partitions for corruption, and checking system partitions

	- `conf diag check`  for checking partitions and fixing corruption
	- `conf diag emergency-shell` for entering in a chroot and automatically binding important virtual filesystems


### installation:

- enable the somano-packages-repo in your Somano installation if not enabled by default.


### Manual installation:

- move the "conf" file binary in any binary folder, like /bin, /usr/bin, etc.
- ok
