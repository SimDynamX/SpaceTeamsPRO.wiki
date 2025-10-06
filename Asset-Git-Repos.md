| [Simulation Development Workflow](Home#simulation-development-workflow) → Local Asset Git Repos |
|------------------------------------|

### Up to date for Platform 0.39.1

Written by Connor Jakubik

> Prerequisites:
> - https://github.com/SimDynamX/SpaceTeamsPRO/wiki/Installation-Setup

---
# Local Asset Git Repos
The main method for downloading others' work or collaborating on changes in ST PRO is through files in the Local Assets folder. This Local Assets folder, for Windows, is `AppData/Local/SimDynamX/STPro/Assets`. This folder is the default folder for saving assets, and is accessible from any installed Space Teams version on the computer.

While these files can be managed manually, it is recommended to use git repositories to handle updating external assets and collaborating on your own asset files. We have a tool in the SpaceCRAFT Unreal Client application for more easily managing git repos in the `/Assets/Repos` folder.


## Git Credential Setup
In order to access private repositories, or to push changes to repositories that you have write access to, you must have credentials set up. These credentials are created and saved after authenticating with GitHub, GitLab, or another git server provider.

To trigger a re-authentication, you need to run a command specific to your Git host.
- For GitHub
  - Ensure GitHub CLI is installed 
    - https://cli.github.com/
  - In a new terminal after the install, run
    ```
    gh auth login --web --git-protocol https
    ```
  - Follow steps on-screen
- For GitLab
  - Ensure GitLab CLI is installed 
    - https://gitlab.com/gitlab-org/cli/#installation
  - (Untested) In a new terminal after the install, run
    ```
    glab auth login
    ```
  - Select `Web`
  - (Untested) Follow steps on-screen

## Cloning a repo
1. Click the `Git Repos & Projects` button on the main menu

    <img width="1415" height="672" alt="image" src="https://github.com/user-attachments/assets/ceee2a39-797b-4ada-a95c-382da45382ff" />

2. Click `Clone a Repo`
3. As shown in the popup, copy the HTTPS .git URL to clone, and paste it into the `HTTPS Clone URL` field.
4. `Clone`
    01. If the repo does not show in the list, try repeating the Git Credential Setup, close and reopen Space Teams, and try again.

## Referencing files here from EntityConfig, SimConfig, etc files
Path references starting with `Local` refer to the /Assets folder.

## Referencing files here from code
You can access it with `spaceteams::path_utils::GetLocalAssetsDir()`/`st.path_utils.GetLocalAssetsDir()` (c++/python).

> Note:
> The other folders in /STPro have these purposes:
> - Config: Configuration files for user-specific settings
> - Output: Default folder for sim output files, accessible with `spaceteams::path_utils::GetLocalOutputDir()`/`st.path_utils.GetLocalOutputDir()`
> - Versions: ST-version-specific install cache directory, which holds a separate Python venv, accessible with `spaceteams::path_utils::GetVersionInstallCacheDir()`/`st.path_utils.GetVersionInstallCacheDir()`