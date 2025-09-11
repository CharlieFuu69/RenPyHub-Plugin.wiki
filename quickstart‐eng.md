<!-- Links de utilidad pública --->
[latest-release]: https://github.com/CharlieFuu69/RenPyHub-Plugin/releases/latest

<p align="center">
  <img width="100%" height="100%" alt="renpyhub-banner" src="https://github.com/user-attachments/assets/c69c9d56-8cf5-4e39-bc3f-170b5f116c94" />
</p>

<h2 align = "center"> Quick start </h2>

## 1. Get the sample project.

Currently, Ren'PyHub has a sample project available to all users that contains the expected workflow for the download system, including a test UI design.

You can get the test project by cloning the repository directly into your Ren'Py project directory using the following command:
```
git clone https://github.com/CharlieFuu69/RenPyHub-Plugin.git
```

This test project is set up to download three sample files (empty bytes) of 150 MB each. The code that powers the plugin is located in the `/game/RenPyHub-Plugin` folder, if you'd like to examine it.

---

## 2. What scripts does the plugin contain?

Here's a detailed summary of exactly what the Ren'PyHub plugin contains. See below:

* **2.1. Script `/game/RenPyHub-Plugin/handlers.rpy`:**

  This script contains the data handlers needed to handle the update check procedures (`UpdateHandler()` class) and the resource download manager (`DownloadHandler()` class).

* **2.2. Script `/game/RenPyHub-Plugin/screens.rpy`:**

  This script contains a sample interface to demonstrate each possible activity in the general Ren'PyHub workflow, as well as additional style blocks for aesthetic purposes. In detail, these are the screens included in the script and their intended use:

  - **2.2.1. Screen `check_updates`:**

    This screen contains the workflow for checking for resource updates. It waits until the check process completes or addresses any errors that may have occurred during the check, typically caused by internet connection failures. In a real-world use case, this screen and its workflow must be present.

  - **2.2.2. Screen `download_assets`:**
 
    <img width="60%" height="60%" alt="image" src="https://github.com/user-attachments/assets/4b8cb8c6-1ecb-4d76-956b-614fdcbcb8c8" />
 
    This screen contains the workflow for downloading resources (if required). Similar to the `check_updates` screen, this screen waits until the data download process is complete or addresses any errors that may have occurred during the download. In a real-world use case, this screen and its workflow must be present.

  - **2.2.3. Screen `msg_dl_confirmation`:**
 
    <img width="60%" height="60%" alt="image" src="https://github.com/user-attachments/assets/7eab4e15-6b8d-4b7d-8e70-863f37629902" />
 
    This screen is a notification window to confirm a potential resource download. Its purpose is to display the total expected download size and warn that download speed may vary depending on the traffic on GitHub or the quality of the internet connection. In a real-world use case, this screen is optional to add, but it's recommended to show the player a confirmation before downloading the resources.

  - **2.2.4. Screen `msg_global_update`:**
 
    <img width="60%" height="60%" alt="image" src="https://github.com/user-attachments/assets/5708b378-dcf0-449d-b848-38141c7c556a" />

    This screen is a notification window to inform the player that a new version of the game is available. It is displayed if the version attached to the `game_status.json` control file differs from the version currently in the `config.version` constant in `options.rpy`, with the goal of prompting the player to go to the developer's website and download the newly compiled game executable. In a real-world use case, implementing this screen is recommended.

  - **2.2.5. Screen `msg_maintenance_notice`:**
 
    <img width="60%" height="60%" alt="image" src="https://github.com/user-attachments/assets/7e2f1f40-3b19-4dd5-8741-1afa54110209" />
 
    This screen is a notification window that appears when the game is undergoing maintenance (if applicable). The behavior is controlled by the `game_status.json` control file. In a real-world use case, implementing maintenance is purely optional, but it can be useful if you want to temporarily block the player from accessing the game while you update packages hosted in your GitHub repository.

  - **2.2.6. Screen `msg_dl_network_error`:**
 
    <img width="60%" height="60%" alt="image" src="https://github.com/user-attachments/assets/b50164e1-ed74-4d11-986b-393f3a4afd6b" />
 
    This screen is a notification window that is displayed when a connection error occurs during the update check procedure (`UpdateHandler()`) or during data download (`DownloadHandler()`). In a real-world use case, this screen should be mandatory to be able to notify errors on the fly.

  - **2.2.7. Screen `msg_dl_complete`:**
 
    <img width="60%" height="60%" alt="image" src="https://github.com/user-attachments/assets/ab1e0484-fae4-4a52-bdf1-eb913bfd1e55" />
 
    This screen is a notification window that appears when the data download process completes successfully. In a real-world use case, it's recommended to implement this screen to notify the player that the game needs to be restarted to apply the changes.

* **2.3. Script `/game/RenPyHub-Plugin/config.rpy`:**
  
  This script contains the configuration needed for Ren'PyHub to work in any game. In more relaxed terms, it's like a form containing the necessary information for Ren'PyHub to contact GitHub and work its magic.

* **2.4. Script `/game/RenPyHub-Plugin/workflow.rpy`:**

  This script contains the standard plugin workflow, including both the sequence for checking for updates and the sequence for downloading data and restarting the game upon completion of a download.

---

<h4 align = "center"> Where do you want to go now? </h4>
<h5 align = "center">
    <a href="https://github.com/CharlieFuu69/RenPyHub-Plugin/wiki"> Main page </a> | 
    <a href="https://github.com/CharlieFuu69/RenPyHub-Plugin/wiki/advices%E2%80%90esp"> Indications and considerations </a>
</h5>