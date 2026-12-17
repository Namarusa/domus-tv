# Domus TV — Home Assistant dashboards on your TV

[![HACS Custom](https://img.shields.io/badge/HACS-Custom-orange.svg)](https://hacs.xyz/docs/faq/custom_repositories/)
[![Validate](https://github.com/Namarusa/domus-tv/actions/workflows/validate.yml/badge.svg)](https://github.com/Namarusa/domus-tv/actions/workflows/validate.yml)

Design TV dashboards in Home Assistant with the mouse, then use them on the **Freebox Player** (Delta / Révolution) or an **LG webOS TV** with the remote: lights, covers and gate, thermostats, locks, sensors with graphs, cameras with action buttons.

![Dashboard on the TV](docs/tv-dashboard.jpg)

This repository holds both parts:

| Part | Folder | What it does |
|---|---|---|
| Home Assistant integration `domus_tv` | `custom_components/domus_tv` | Adds a **Domus TV** page (editor + pairing), stores dashboards, serves them to the Player |
| Freebox app **Domus** | `tv/` | QML app for the Freebox Player, launched in developer mode (see Setup) |
| Web app **Domus** | `web/` | Same app for LG webOS (and later Samsung, Android TV); reuses the logic in `tv/js` |

## Setup

About 15 minutes. You need Home Assistant with HACS, the Freebox Player, and a computer (Windows, macOS or Linux)
on the same network as the Player.

### 1. Install the integration in Home Assistant

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=Namarusa&repository=domus-tv&category=integration)

Or in HACS: **⋮ → Custom repositories** → `https://github.com/Namarusa/domus-tv`, type **Integration** → download
**Domus TV** → restart Home Assistant. Without HACS: copy `custom_components/domus_tv` into `config/custom_components/`
and restart.

Then **Settings → Devices & services → Add integration → Domus TV**. A **Domus TV** page appears in the sidebar
(admins only).

### 2. Turn on developer mode on the Freebox Player

The Freebox app is not installed from the FreeStore: it runs in the Player's developer mode and is launched from your
computer. (If you do find **Domus** in the FreeStore on your Player, install it from there and go to step 4.)

On the Player, open the system settings (**Réglages**) with the remote and turn on **Mode développeur**.

### 3. Launch Domus from your computer

1. Get this repository on the computer: **Code → Download ZIP** on GitHub and unzip it, or `git clone` it.
2. Run the launcher:
   - Windows: double-click `tv/deploy.bat` (needs Python 3; it installs the rest).
   - macOS / Linux: `pip3 install zeroconf`, then `python3 tv/tools/deploy.py`.
3. The launcher finds the Player on the network. If it does not, give the Player's IP address:
   `python3 tv/tools/deploy.py -t 192.168.1.50`. It remembers it in `tv/tools/player.txt`.

Domus opens on the TV and the window shows its log (Ctrl+C stops it). Domus is not installed on the Player: keep the
window open while you use it, and run the launcher again to reopen Domus after quitting it or restarting the Player.

### 4. Pair the TV with Home Assistant

1. On the TV, type the Home Assistant address with the remote, for example `http://192.168.1.10:8123`
   (not a `10.0.0.x` address, see [Network note](#network-note)).
2. The TV shows a 6-digit code. In Home Assistant, open **Domus TV → Écrans** and type the code and a name for the TV.

The TV receives a long-lived token for your user; revoke it from the same page at any time. Its first dashboard is
empty until you design one.

### 5. Design dashboards

![Editor](docs/editor.png)

- One tab per dashboard (they become pages on the TV), 3 to 8 columns, drag tiles to reorder.
- Per tile: entity, type, name, icon, colour, size, **graph** (sensors: 6 h → 7 days) and up to 4 **linked actions** (e.g. gate + front door on a camera tile).
- **Toute une pièce** adds every visible entity of an area in one click.
- Save: the TV updates within 2 seconds.

![Camera with linked actions](docs/tv-camera.jpg)

## Remote

| Key | Action |
|---|---|
| Arrows | move between tiles |
| OK | main action (toggle, run scene, open camera…) |
| Info | detail panel: brightness, setpoint, cover position, 24 h graph, linked actions |
| Menu | dashboards, reload, change address |
| P+ / P-, 1–9 | change dashboard |
| Back | close; twice to quit |

Locks always ask for a second OK.

## Network note

The Player must reach Home Assistant at a non-`10.0.0.x` address: the Player uses 10.0.0.x internally. If Home Assistant sits behind another router on 10.0.0.x, forward TCP 8123 from that router's Freebox-side address.

## API used by the Player

| Endpoint | Auth |
|---|---|
| `POST /api/domus_tv/pair/start`, `GET /api/domus_tv/pair/poll/{secret}` | none (pairing only) |
| `GET /api/domus_tv/layout`, `/states`, `/history` | Bearer |
| `POST /api/domus_tv/action` | Bearer — only entities placed on a dashboard |

---

Unofficial project, not affiliated with Home Assistant, the Open Home Foundation or Free. Icons: Material Design Icons (Apache 2.0).

## Languages

English and French. The Home Assistant page follows the Home Assistant instance's language.
The Freebox app starts in French, the LG app and wall screens in English; each screen can switch
language from its menu (≡ or Menu key → Language), and remembers it.
All screen text lives in `tv/js/i18n.js` (shared by every app): to add a language, copy the `en` block,
translate it, add it to `LANGUAGES`, and add the same keys to `STR` in `custom_components/domus_tv/frontend/panel.js`.

## Wall screens and browsers

Home Assistant serves the same app at **`http://<your-HA>:8123/domus_tv/screen`**. Open it on a wall tablet
(full screen, e.g. Fully Kiosk Browser) and pair it with the code shown, like a TV.
Options: `?dash=2` opens the 2nd dashboard, `&name=Cuisine` names the screen.
Tap a tile to act, long-press for details, swipe up/down to scroll and left/right to change dashboard, ≡ for the menu.
`web/tools/build.py` refreshes the copy shipped in `custom_components/domus_tv/app/`.

## LG webOS TV (beta)

The web client in `web/` is the same app as the Freebox one (same dashboards, pairing, cameras, linked actions).
It reuses `tv/js/model.js`, `mdi.js` and `theme.js`; `web/tools/build.py` wraps them for the browser.

```
python3 web/tools/build.py --url http://192.168.1.10:8123 --ipk   # needs: npm i -g @webos-tools/cli
```

This gives `web/dist/www/` (open `index.html` in a desktop browser to try it) and `web/dist/*.ipk` for the TV.

Install on the TV in developer mode: create a free account on webostv.developer.lge.com, install the
**Developer Mode** app from the LG Content Store, sign in and turn it on, then from the PC:

```
ares-setup-device            # add the TV: its IP, port 9922, user prisoner
ares-novacom --device tv --getkey   # passphrase shown in the Developer Mode app
ares-install --device tv web/dist/fr.namarusaja.app.domus_1.2.0_all.ipk
```

Remote: arrows + OK, **Back** (twice to quit), **red** = menu, **green** or **Info** = details,
**CH+/CH−** or **1–9** = switch dashboard. The Magic Remote pointer works too (hover to select, click to act).
