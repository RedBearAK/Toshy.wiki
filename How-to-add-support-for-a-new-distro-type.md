## Intro

The Toshy installer script is written in Python and has evolved to have some significant modularity that makes it a bit easier to add support for new distro types and/or package managers. The installation of Python packages in the Python virtual environment requires a minimal complement of native packages to be installed, to allow the build process of certain Python packages to succeed.  

This Wiki article will explain (mainly to myself for the next time I have to do this again 🧠❓) the basic structure of how the Toshy installer script manages to install on different distro types where different package managers are in use, and often very different native package names are needed to support installing/building the Python virtual environment packages.  

Perhaps someone with a lot of knowledge could eventually turn this into a proper cross-distro packaging strategy, but that's beyond me right now. The current script has difficulties with containers (e.g., distrobox, toolbox, podman) and unusual environments like NixOS.  

## Components involved

1. Map of general distro type to list of specific distro IDs

    - Examples of distro groups: 'fedora-based', 'arch-based'
    - Examples of distro IDs: 'fedora', 'debian', 'manjaro'

1. Map of distro type to list of native package names

1. Class with static methods to handle difficult distro variants

    - `DistroQuirksHandler` (usually not needed)

1. Class with methods to use a given package manager command

    - Use as global class instance `native_pkg_installer`

1. Variables with lists of distro IDs that use each package manager

    - Example: `dnf_distros` is a list of all distro IDs that use DNF

1. Utility class with methods that provide install logic for distro type

    - `PackageInstallerDispatcher`

1. Dispatch map that (only) calls upon the correct class method

    - `pkg_mgr_dispatch_map`


## Steps to add support for a completely new distro type

So to add support for a completely new distro type that uses a different package manager, you'd need to complete all these steps:  

1. If the new distro type can be called `newtype`, add a `newtype-based` key name into the `distro_groups_map` dictionary structure. The value attached to that new key should be a list of **_at least one_** distro ID (not the long "nice" name, the shortened "ID" you find in `/etc/os-release`).  

1. Add the same `newtype-based` key into the `pkg_groups_map` dictionary structure, with a value that should be a list of package names, modeled off the existing lists of package names that work for other distros, but tailored to the new distro type. (This will almost always require some trial-and-error testing after the rest of the steps are completed. It's best to do this kind of testing in a virtual machine where you have a clean snapshot of the just-installed state of the distro.)  

1. If the distro ends up requiring some unusual adjustments before doing the step of actually installing the native package list, a new method may need to be added to the `DistroQuirksHandler` utility class (don't forget the `@staticmethod` decorator, and leave out the `self` argument from the method/function definition). But this is not typically necessary, unless you're insane enough to try to get Toshy to install on a distro like CentOS 7. And who would do something like that? 👋😄  

1. As part of handling quirks, there are dictionary structures (`extra_pkgs_map` and `remove_pkgs_map`) that allow adding or removing packages from the full package list, for some oddball distro variants that don't quite work with the standard package list that works without issue for other distros of the same type. Usage examples are provided as comments within each of those structures.  

1. Stage a new empty list variable for the new package manager type. Then within the `try/except` block below it, add the new list of distro IDs (that was created earlier) to the new empty list variable.  

1. Create a method/function dedicated to installing on this distro type (named after the package manager type, like `install_on_apt_distro`), and add it to the `PackageInstallerDispatcher` utility class. Often, all it has to do is call the `native_pkg_installer` object to access the `native_pkg_installer.install_pkg_list()` method. The command list to give that method MUST include the option for the package manager that causes it to run "non-interactively" (without needing user input). The non-interactive option for package managers will typically cause it to automatically answer "no" when there is some kind of package conflict that the package manager can't automatically fix, so that's generally not something to worry about. On some distros it is useful to pre-filter the package list (`cnfg.pkgs_for_distro`) before the install attempt, so the package manager doesn't try to "reinstall" some packages or show a lot of complaints in the terminal. There are examples in existing `install_on_[package manager]_distro` methods in the `PackageInstallerDispatcher` utility class for how to do this. Depends on the package manager options. 

1. Add the new method from `PackageInstallerDispatcher` into the "dispatcher" dictionary structure (`pkg_mgr_dispatch_map`) inside the main installer function (`install_distro_pkgs()`). When the distro's ID is found within one of the package manager's distro ID lists, the correct method in `PackageInstallerDispatcher` will be called to invoke the installing of the packages in the correct package list. (Caveat: Make sure same the distro ID is not found in multiple distro groups, which could lead to the wrong package manager getting called. There's no automatic logic to prevent that mistake.)

1. Test the installer script on a fresh install of the new distro type, in a virtual machine where you have a "clean" snapshot that you can revert to, until you are certain the new additions to the installer script results in no install errors and a fully working setup of Toshy. 

1. Submit a pull request if you think you've got it working for a new distro type. 

## Comments

Because of this logical modularity, I was able to add support for distros like Void Linux and openSUSE Aeon/Kalpa after just a few hours in each case. Even though they required a completely different package manager and/or a different list of package names.  

The main difficulty on something fundamentally different from all existing supported distro types is just figuring out the correct package names. This usually involves a lot of googling error messages and getting one of the A.I. LLMs to produce some wild guesses on replacement package names that might fix those errors on the specific distro type.  
