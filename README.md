# Chromium to Firefox extension
A Chromium extension to open URLs in Firefox with a right-click.

Personally, I like to separate regular web browsing from my core email, calendar and other apps.
I use Chromium for all Google apps, and Firefox for everything else.
If an email contains a link, I need to copy it, switch to Firefox, and paste it.
This extension streamlines that process by adding Firefox to the menu when you right-click a link.

The solution consists of a Chromium extension and a small Python server that accepts URLs and
launches Firefox to open them. This may seem like more than is needed, but my setup has some restrictions:
- Ubuntu
- Chromium installed as a snap
- Firefox installed as a snap

Chromium as a snap has greater restrictions than Chromium installed traditionally (in `/usr/bin` or `/usr/local/bin`).
For example, it cannot run a bash script that could launch Firefox with a specific URL.
Fortunately, Chromium can call a local HTTP server, which then launches Firefox.

## How it works

```mermaid
flowchart LR
    subgraph Chromium["Chromium browser (snap)"]
        Ext["Extension<br/>background.js"]
    end
    Server["Python relay server<br/>firefox_relay_server.py<br/>localhost:18080"]
    Firefox["Firefox browser (snap)"]

    User(["User right-clicks a link →<br/>Open link in Firefox"]) --> Ext
    Ext -- "HTTP POST /open<br/>{ url }" --> Server
    Server -- "runs: firefox URL" --> Firefox
```

1. The user right-clicks a link in Chromium and chooses **Open link in Firefox**.
2. The extension sends the link's URL to the local relay server.
3. The server launches Firefox with that URL.

## Files

- `manifest.json` — the extension manifest.
- `background.js` — adds "Open link in Firefox" to the right-click menu for links and sends the URL to the local server.
- `firefox_relay_server.py` — a local server (port 18080) that receives URLs and opens them in Firefox.
- `chromium-firefox-relay.desktop` — a desktop launcher that starts the relay server and Chromium together.

## Instructions

### Requirements

- Chromium
- Firefox, available on your `PATH` as `firefox`
- Python 3 (standard library only; no packages to install)

### 1. Get the code

Clone this repository into a regular (non-hidden) folder in your home directory, for example `~/bin`.
Chromium as a snap can only read files in your home directory, and not in hidden folders such as `~/.local`.

```bash
mkdir -p ~/bin && cd ~/bin
git clone <repository URL> chromium_to_firefox_extension
```

### 2. Load the extension in Chromium

1. Open `chrome://extensions` in Chromium.
2. Turn on **Developer mode** (top-right corner).
3. Click **Load unpacked** and select the `chromium_to_firefox_extension` folder.

### 3. Start the relay server

The extension sends links to the server at `http://localhost:18080`, so the server must be running whenever you use it.
To test it, start it in a terminal:

```bash
python3 ~/bin/chromium_to_firefox_extension/firefox_relay_server.py
```

Then right-click any link in Chromium and choose **Open link in Firefox**.

### 4. (Optional) Start the server with Chromium automatically

`chromium-firefox-relay.desktop` is a launcher that starts the server and Chromium together.

1. Edit the `Exec=` line and replace `<<PATH TO EXTENSION>>` with the folder that contains the repository (for example `~/bin`).
2. Install the launcher:

   ```bash
   cp chromium-firefox-relay.desktop ~/.local/share/applications/
   ```

3. Search for **Chromium Firefox Relay** in your app launcher and use it in place of the regular Chromium icon.

### Troubleshooting

- **Nothing happens when you click the menu item:** check that the server is running and that port 18080 is free.
  Errors appear in the extension's service worker console (`chrome://extensions` → **Inspect views: service worker**).
- **The menu item is missing:** reload the extension from `chrome://extensions`.
