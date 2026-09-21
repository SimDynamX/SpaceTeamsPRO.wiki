| [Installing Space Teams](Home#installing-space-teams) → Installation & Setup |
|------------------------------------|

### Up to date for Platform 0.54.2

Written by Connor Jakubik

---

> [!NOTE]
> We are in the testing phase of our Launchpad installer application. There are a few issues that a user may probably encounter when using Launchpad at the moment. The .zip download will continue to work but may be set to an outdated version of STP.

01. Ensure you've made an account on [spaceteamspro.com](https://www.spaceteamspro.com/) and filled out your account registration information. You can test this by logging in again on [spaceteamspro.com](https://www.spaceteamspro.com/).
01. Install the `Launchpad` installer program.
    01. This is available on [spaceteamspro.com](https://www.spaceteamspro.com/) after making an account.
    01. Click the `Download` section.
    01. Click `Download Launchpad for Windows` or similar for your OS.
    01. Run and complete the downloaded `Space Teams Launchpad...` `.msi` installer for Launchpad.
01. Install a version of Space Teams PRO
    01. Open the `Space Teams Launchpad` application.
        01. Space Teams Launchpad may auto-update itself on startup.

        <img width="798" height="624" alt="Screenshot 2026-09-09 223157" src="https://github.com/user-attachments/assets/cef57916-db07-44f6-80c2-8eb5441026e1"/>
    01. Choose a version out of the `Available Versions`
    01. Click `Install`
    01. Tweak settings if you wish. Most important is the `Profile Path`. This is where the installation of STP will go on your computer. Ensure you have available storage space larger than the size of the version you are installing on that disk.
        01. The default Users/Public folder will typically not require Admin permissions to install or run STP.
    01. Click `Install`
        01. If you close the installer program or allow your computer to sleep without having cancelled or completed the install, there is a risk of leaving the program part-installed. 
            01. Please contact support@simdynamx.com if you find yourself unable to install a STP release.
        01. Progress information should show on-screen.
01. Alternative .zip download
    > 01. Download the `.zip` file of the latest version of SpaceTeamsPRO.
    >     01. This is available on [spaceteamspro.com/download](https://www.spaceteamspro.com/download) after making an account.
    >     01. If the .zip download fails, you can use these instructions for a download-with-retries: https://github.com/SimDynamX/SpaceTeamsPRO/issues/171#issuecomment-3947858994
    > 01. Extract the contents of the `.zip` file inside your `Downloads` folder (or another folder where you can modify files).
    >     01. If your `Downloads` or `Documents` folder is hosted on a network, or synced with OneDrive, don't extract the `.zip` there! You may instead extract the `.zip` into `C:\Users\Public\` in order to make sure the Space Teams application files exist _only_ locally on your computer.
    >     01. The folder must not be too deep; long file paths will break Windows zip extraction and the FirstTimeSetup script. You might need to move the extracted SpaceTeamsPRO folder up in the file hierarchy to avoid this.
01. Run the Prerequisites Installer for your OS
    01. From Launchpad, click the folder icon on an Installed Profile to open the installation folder.

        <img width="940" height="523" alt="image" src="https://github.com/user-attachments/assets/03bdb3f8-22b4-43ea-8fb9-603ca8888cd5" />
    01. Double Click on `SpaceCRAFT/FirstTimeSetup.bat`.

        <img width="667" height="426" alt="image" src="https://github.com/user-attachments/assets/428a2aa0-85f1-4c1c-b4e7-74cd8177a88b" />
    01. This script will take some time to run for the first time on your computer, from minutes to 1-2 hours depending on your internet and computer.
    01. Once the script finishes, it will either have reported reported an error, or it will look like this. Press `Enter`/`Return` to exit.
        
        <img width="1178" height="601" alt="image" src="https://github.com/user-attachments/assets/360e1b27-46ac-4d6f-9360-a3329168a5b3" />
    01. If this was your first time ever running our `FirstTimeSetup.bat` on this computer, **run it a second time (workaround for a bug)**.
01. Run the `SpaceCRAFT` application
    01. From Launchpad, click the folder icon on an Installed Profile to open the installation folder.

        <img width="940" height="523" alt="image" src="https://github.com/user-attachments/assets/03bdb3f8-22b4-43ea-8fb9-603ca8888cd5" />
    01. Double Click on `SpaceCRAFT/SpaceCRAFT.exe`.

        <img width="783" height="456" alt="image" src="https://github.com/user-attachments/assets/88fcd2ca-f31e-4a67-a489-dd7194ea02b8" />
    01. If you get an error mentioning `StackWalk`, it's ok to ignore (close the error popup).
    01. If you get a Windows Defender SmartScreen "Windows protected your PC" popup, click `More Info`, then `Run anyway`.
    01. If you get a "Windows Firewall has blocked some features of this program" alert for letting Space Teams' connection to our servers through your firewall, press `Allow access`.
01. You should now be presented with a login screen; follow instructions on screen.

## Updating Space Teams PRO

01. If you made modifications to the files in the installation directory (as opposed to the Local Assets directory), consider NOT deleting the old version until you are sure your modifications have been copied over and work on a fresh version.
01. If you are updating an install to the latest version, use the `Update` button in Launchpad.
    01. FirstTimeSetup.bat will be required again after the update.
01. Otherwise, follow the `Install a version of Space Teams PRO` instructions above to install another version of STP.
01. Optionally delete the old STP
    01. Click the gear (settings) icon on the Installed Profile you would like to delete.
    01. Click `Delete Installation` and confirm.
    01. Wait for a few seconds to a few minutes depending on your computer's storage speed.


## Next Steps
- Do the [Starting your First Sim](Starting-your-First-Sim) tutorial.
- See more instructions and documentation back on the [wiki homepage](Home#installing-space-teams).
- If you want to start programming to create and modify simulation behaviors, go through the docs in the [Simulation Development Workflow section](Home#simulation-development-workflow).
    - Space Teams works "out of the box" (precompiled binaries, etc) without this extra setup, but it's necessary before modifying code.
