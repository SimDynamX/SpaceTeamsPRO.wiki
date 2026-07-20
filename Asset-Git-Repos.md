| [Simulation Development Workflow](Home#simulation-development-workflow) → Local Asset Git Repos |
|------------------------------------|

### Up to date for Platform 0.44.1

Written by Connor Jakubik

> Prerequisites:
> - https://github.com/SimDynamX/SpaceTeamsPRO/wiki/Installation-Setup

---
# Local Asset Git Repos
The main method for downloading others' work or collaborating on changes in ST PRO is through files in the Local Assets folder. This Local Assets folder, for Windows, is `AppData/Local/SimDynamX/STPro/Assets`. This folder is the default folder for saving assets, and is accessible from any installed Space Teams version on the computer.

While these files can be managed manually, it is recommended to use git repositories to handle updating external assets and collaborating on your own asset files. We have a tool in the SpaceCRAFT Unreal Client application for more easily managing git repos in the `/Assets/Repos` folder.


## Git Credential Setup
In order to access private repositories, or to push changes to repositories that you have write access to, you must have credentials set up. These credentials are created and saved after authenticating with GitHub, GitLab, or another git server provider.

> [!NOTE]
> GitHub Desktop handles credentials separately from the Git command-line program.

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

## Pushing and Pulling Changes
In a simplified git interface, we show the branch that the repository is checked out to, and a status of the repository. Hover over the status icons to see a more detailed status. If `Pull` is displayed, the remote (where you cloned from) has commits (changes) on it that you don't yet have on your computer. If you click `Pull`, the tool attempts to download and apply those changes. If `Push` is displayed, you have changed files or commits that do not exist on the remote. If you click `Push`, the tool gathers all of your changed files in that repo, makes a commit with those changes, and uploads that commit to the remote.

<img width="1408" height="222" alt="image" src="https://github.com/user-attachments/assets/df7d202d-c54f-429a-b043-85f0ce8a8caa" />

If you encounter an error or require more advanced git operations such as checking out branches, merge conflict resolution, etc, please instead use a git GUI such as those built into various IDEs or GitHub Desktop, or use the git command line.

## Using GitHub Desktop for extended functionality
After cloning using the method above, you can also add the repository to your GitHub Desktop program to take advantage of the GUI.
01. `File`->`Add local repository...`
01. Navigate to `C:\Users\<yourself>\AppData\Local\SimDynamX\STPro\Assets\Repos`
01. Select the folder of the repo you are adding
01. `Add repository`, then if prompted `Initialize Git LFS`

---

# Using assets from Local Asset Git Repos

## Running a sim
In the `Sim` section of the main menu, switch to the `User-Made Sims` to see sim configs in the Local Assets directory:

<img width="720" height="348" alt="image" src="https://github.com/user-attachments/assets/b4baccc4-c10f-49aa-ae8a-774233dcc84e" />


When running from command line, prefixing `Local` refers to the Local Assets folder (in AppData). Examples:
- `run_Server.exe --sim=Local/...path from STPro/Assets....simconf`
- `run_Server.exe --sim=Local/Repos/Repo-Name/...path inside repo....simconf`


## Referencing files here from EntityConfig, SimConfig, etc files
Path references starting with `Local` refer to the `/Assets` folder.

For example, here is how to reference a Python System that is in a user-assets repo from a SimConfig.

```json
"Systems": [
      {
        "Nametag": "MyPythonSystem1",
        "Source": "Local/Repos/my-special-repo/my_python_sys.py",
        "Type": "Python",
        "Active": true,
        "Inst_Parameters": {
        }
      },
```

## Referencing files here from code
You can access it with `spaceteams::path_utils::GetLocalAssetsDir()`/`st.path_utils.GetLocalAssetsDir()` (c++/python).

> [!NOTE]
> ### The other folders in /STPro have these purposes:
> - Config: Configuration files for user-specific settings
>   - `GetLocalConfigDir()`
> - Output: Default folder for sim output files
>   - `GetLocalOutputDir()`
> - Versions: ST-version-specific install cache directory, which holds a separate Python venv and other files
>   - `GetVersionInstallCacheDir()`