# Chromium-to-Firefox extension

![License](https://img.shields.io/github/license/44digits/chromium_to_firefox_extension)
![Platform](https://img.shields.io/badge/platform-Ubuntu%20%28Snap%29-E95420)
![Browsers](https://img.shields.io/badge/browsers-Chromium%20%7C%20Firefox-blue)

This extension adds a right-click option for opening links from Chromium in Firefox.

It was created to keep Google applications (such as Gmail and Gemini) in Chromium while
opening other websites in Firefox. Right-click any link in Chromium and select the option
to open it in Firefox.

## Prerequisites

This extension was created for a specific setup:
- Ubuntu
- Chromium installed as a Snap
- Firefox installed as a Snap, available on your `PATH` as `firefox`
- Python 3 (standard library only; no packages to install)

Snap-packaged Chromium has tighter restrictions than a traditional installation in
`/usr/bin` or `/usr/local/bin`. For example, it cannot directly run a shell script to
launch Firefox with a specific URL. This extension therefore includes a small Python
server that Chromium can contact on the local machine.

## How it works

```mermaid
flowchart LR
    subgraph Chromium["Chromium browser (snap)"]
        Ext["Open in Firefox extension<br/>open-in-firefox.js"]
    end
    Server["Python relay server<br/>open-in-firefox-server.py<br/>localhost:18080"]
    Firefox["Firefox browser (snap)"]

    User(["User right-clicks a link →<br/>Open link in Firefox"]) --> Ext
    Ext -- "HTTP POST /open<br/>{ url }" --> Server
    Server -- "runs: firefox URL" --> Firefox
```

1. The user right-clicks a link in Chromium and chooses **Open link in Firefox**.
2. The extension sends the link's URL to the local relay server on port 18080.
3. The server launches Firefox with that URL.

The extension consists of four files:
- `manifest.json`: Defines the extension for Chromium.
- `open-in-firefox.js`: Adds the right-click option and forwards selected link URLs.
- `open-in-firefox-server.py`: Runs the Python server that receives requests on port 18080.
- `open-in-firefox.desktop`: Launches the Python server and Chromium together.

## Installation

### 1. Get the code

Clone this repository into a regular (non-hidden) folder in your home directory, for example `~/bin`.
Snap-packaged Chromium can only read files in your home directory, and not in hidden folders such as `~/.local`.

```bash
mkdir -p ~/bin && cd ~/bin
git clone <repository URL> chromium_to_firefox_extension
```

### 2. Load the extension in Chromium

1. Open `chrome://extensions/`.
2. Turn on **Developer mode** in the upper-right corner.
3. Select **Load unpacked**, then choose the directory containing `manifest.json`.

### 3. Start the relay server

The extension sends links to the server at `http://localhost:18080`, so the server must be running whenever you use it.
To test it, start it in a terminal:

```bash
python3 ~/bin/chromium_to_firefox_extension/open-in-firefox-server.py
```

Then right-click any link in Chromium and choose **Open link in Firefox**.

### 4. (Optional) Start the server with Chromium automatically

`open-in-firefox.desktop` is a launcher that starts the server and Chromium together.

1. Edit the `Exec=` line and replace `<<PATH TO EXTENSION>>` with the folder that contains the repository (for example `~/bin`).
2. Install the launcher:

   ```bash
   cp open-in-firefox.desktop ~/.local/share/applications/
   ```

3. Search for **Open in Firefox** in the Ubuntu app menu, add it to the dock, and use it in place of the regular Chromium icon.

## Troubleshooting

- **Nothing happens when you click the menu item:** check that the server is running and that port 18080 is free.
  Errors appear in the extension's service worker console (`chrome://extensions` → **Inspect views: service worker**).
- **The menu item is missing:** reload the extension from `chrome://extensions`.

## Limitations and security

This extension is intended for a single user and is not configured for system-wide use.
The Python server does not authenticate requests.
It listens on the local machine and opens URLs requested by clients that can reach it.
