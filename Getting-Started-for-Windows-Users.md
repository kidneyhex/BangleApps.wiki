## 1 - Prerequisites

- Git for Windows: https://git-scm.com/download/win
- An editor / IDE: Visual Studio Code or VSCodium
  - VSCodium (open-source of vscode): https://vscodium.com/
  - VS Code: https://code.visualstudio.com/

## 2 - Clone the Repository

Open Git Bash and navigate to the folder where you want to put the repository.

Example: I store my local repos in `C:\home\code\GitHub`  so I navigate there with:

```bash
cd /c/home/code/GitHub/
```
  
Once in the parent folder you'd like to add the repository into, run the following to get the repository and the submodules (`core`, `webtools`).

```bash
git clone --recursive https://github.com/${username}/BangleApps.git
```

### Alternative
If you forgot `--recursive` or already have a cloned repo but are missing the `core` and `webtools` submodules, you can load them by running this in the `BangleApps` folder:

```bash
git submodule update --init --recursive
```

## 3 - Open the Repo in VS Codium

If you're still in Git Bash, just navigate into the `BangleApps` folder and enter
``` bash
# for VS Codium
codium .
# for VS Code
code .
```

Otherwise, in `VS Code`/`Codium` go to `File` -> `Open Folder` and open the `BangleApps` folder

> Side Note: `Workspaces` in vscode take some getting used to. I think of them like Projects, where you can add things to them but they're just a ".workspace" file stored somewhere with a list of settings and what folders are in the workspace. 

> Side Note 2: VS Code also asks if you trust authors and/or publishers for things. For the following assume "Yes" is always the answer to go with.

## 4 - Install Live Server

`Live Server` is an extension for VS Code that makes it easy to open the current workspace in a "server".

(optional) a thorough Youtube tutorial: https://www.youtube.com/watch?v=_Tl-6HeV0Rc

In VS Code/Codium:
1. Select the Icon with 4 cubes, one of them askew to get to Extensions

2. Search for `live server`

3. Select "Install". It will popup asking if you trust the publisher; select Yes.

<img width="600" alt="Installing the Live Server Extension" src="https://github.com/user-attachments/assets/c8f7676c-a6fd-4730-94e0-4230604d070c" />

## 5 - Using Live Server

> Note: When you first run Live Server, Windows security will popup asking if you want to allow VSCode/Codium to access the network. Select allow/yes.

Once it finishes installing, a "Go Live" button will be in the bottom right status bar. If you click on it, a browser window will open up trying to load the index.html of whatever workspace you're in.

<img height="100" alt="Live Server - Go Live Button" src="https://github.com/user-attachments/assets/116b8a46-6f98-47e3-8d77-ce0ec73e229a" />

Pressing "Go Live" will start up a server. The "Go Live" button will change to "Starting..." then an icon for shutting down the server. The server will also shutdown if you close VS Code.

> Note: If you make code changes, it will cause the server to automatically refresh the page.


## Troubleshooting

### HTTPS Warning

If you get the message `STOP! This page must be served over HTTPS` it is because you're visiting on `127.0.0.1` and the app loader is looking for `localhost`.

<img height="300" alt="HTTPS Message" src="https://github.com/user-attachments/assets/3ea64265-c8be-4dce-8627-738d59a31bb2" />

You can configure Live Server to always use `localhost` instead of `127.0.0.1` when opening up pages:
1. Go to the Extensions sidebar
2. Search for the Live Server extension
3. Click the gear icon next to it
4. Select "Settings"
4. On the settings page, find the Host setting and change it to localhost

<img height="500" alt="Pasted image 20251121174159" src="https://github.com/user-attachments/assets/5056573c-ad54-45ee-8a9f-2c11b69e6c9a" />

### No Apps Showing Up

For now, the app loader requires either a local `apps.local.json` file that lists apps, or that the server provide a directory listing. It doesn't like the way Live Server does its directory listing.

You can build the `apps.local.json` by:

1. Opening Git Bash and navigating to the BangleApps folder
2. Running the command:
``` bash
bash ./bin/create_apps_json.sh apps.local.json
```

> Note: You'll probably need to be sure to use `Git Bash` for this rather than other terminals, or it may not run properly.





