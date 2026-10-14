| [Simulation Development Workflow](Home#simulation-development-workflow) → Python Developer Setup |
|------------------------------------|

### Up to date for Platform 0.50.0

Written by Connor Jakubik

> Prerequisites:
> - https://github.com/SimDynamX/SpaceTeamsPro/wiki/Installation-Setup

---

# Python Developer Setup

### NOTE: You really cannot skip any steps when going through this, besides the steps marked things like "ONLY IN PLATFORM VERSIONS _" when your version / OS does not apply. You need to read all of the bullet points as you are going through or you will encounter issues that make the process take longer.

---
# Changelog
- `2024/11/11` Transferred newer setup instructions from Lunar SAR API docs.
- `2023/09/14` Initial copy from internal developer documentation.

---
# First, change these OS settings
01. For Windows:
    01. Enable long path lengths (Run terminal as admin) (https://learn.microsoft.com/en-us/windows/win32/fileio/maximum-file-path-limitation?tabs=powershell#enable-long-paths-in-windows-10-version-1607-and-later)
    01. (Optional) File Explorer
        01. View Hidden Files (https://support.microsoft.com/en-us/windows/view-hidden-files-and-folders-in-windows-97fbc472-c603-9d90-91d0-1166d1d9f4b5)
        01. View File Extensions (https://www.howtogeek.com/205086/beginner-how-to-make-windows-show-file-extensions/)
    01. **OneDrive / Backup & Sync with Google Drive**
        01. **Be very wary of whether these affect the directories you place Platform files in! Many developer projects are VERY MUCH NOT friendly with these file syncing programs, as they have lots of tiny files that get regenerated often, and many huge files that result in a slow sync. It's not useful to have a backup of Platform files or any other GitHub repo, because once you commit and push changes, they're already backed up in GitHub. It's often very difficult or tedious to remove these files from the sync'd data once they've been sync'd.**
        01. You might want to disable these services in their entirety.
        01. `AppData/Local` and `AppData/LocalLow` are typically not synced by default.

# How to set up your development environment

There are several ways to do python development; here is one way that is the typical way we at SimDynamX set it up.
01. Install Visual Studio Code <https://code.visualstudio.com/> and open it
01. Do `Open Folder` to `C:\Users\YOUR WINDOWS USERNAME\AppData\Local\SimDynamX\STPro`
01. Open one of the .py files in `/Assets/Repos/`, or create one yourself in `/Assets` and open it.
01. If prompted, install the recommended python extensions, and wait for those installs to complete
01. Set your Python interpreter to the one that was installed during setup
    01. While having a python file open, click the python version number in the bottom right of the screen
        ![image](https://github.com/user-attachments/assets/c1a3463e-022e-4e53-a5c2-a65054310486)
    01. At the top of the screen, click `Enter interpreter path...`
        ![image](https://github.com/user-attachments/assets/6f34a07e-3a27-4ef2-8d17-4f8c3a68ef99)
    01. Click `Find...`
    01. Navigate to `AppData\Local\SimDynamX\STPro\Versions\`(the highest version number in there)`\py\Scripts` and select `python.exe`, then `Select Interpreter`
        ![image](https://github.com/user-attachments/assets/1491758f-9348-430e-987f-4c45a66e33a5)
    01. Should now be switched to the correct python interpreter
        ![image](https://github.com/user-attachments/assets/aa5fceb4-7686-43b4-a5f0-bed983bb05ce)
    01. And you should get syntax highlighting for the `spaceteams` python module.
        ![image](https://github.com/user-attachments/assets/98ce0980-be6c-4384-8173-fbab4d2c1f6b)


# General process for adding or modifying Python behavior in a Space Teams simulation:

01. Editing Python scripts that use the `spaceteams` module to interface with either [SimConfig](The-Sim-Config) / [EntityConfig](The-Entity-Config) objects or [Entities](The-Entity) in a running simulation.
01. Modifying a [Sim Config](The-Sim-Config) to:
    01. Declare a [System](The-System) Instance of `Python` type that uses a particular python script as its `Source` path.
    01. Assign that System Instance's `Nametag` to the `Systems` on any Entities it should "see"/affect.
01. Run that simulation through one of a number of methods.

## Further Documentation
* [How To Start a Sim](How-To-Start-a-Sim)
* [Making a New Python System](Make-New-Python-System)
* [Python API Documentation](Python-API-Docs)