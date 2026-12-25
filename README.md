<p align="center"><img src="docs/images/hero.png" alt="Island on a Mac: a black island at the top of the screen showing a video that plays in Chrome" width="100%"></p>

<p align="center">
  <a href="https://github.com/semihakyz-lab/Island/releases/latest"><img src="https://img.shields.io/github/v/release/semihakyz-lab/Island?style=for-the-badge&label=version&color=2E7D8C" alt="Version"></a>
  <img src="https://img.shields.io/badge/macOS-12%2B-111111?style=for-the-badge&logo=apple" alt="macOS 12 or later">
  <img src="https://img.shields.io/badge/Universal-Intel%20%2B%20Apple%20Silicon-4A4A86?style=for-the-badge" alt="Intel and Apple Silicon">
  <img src="https://img.shields.io/badge/price-free-E79A8B?style=for-the-badge" alt="Free">
</p>

<h3 align="center"><a href="https://github.com/semihakyz-lab/Island/releases/latest/download/Island.zip">⬇ Download Island</a></h3>
<p align="center"><a href="#install">How to install</a> · <a href="PRIVACY.md">Privacy</a> · <a href="CHANGELOG.md">What's new</a> · <a href="README.tr.md">Türkçe</a></p>

Island turns the top of your screen into a small living place. It grows around the notch of a MacBook, and on every other Mac it is a quiet black capsule. Music, timers, files, calendar, colours and AirPods are one hover away. And when you feel like it, it snows on your Dock.

<p align="center"><img src="docs/images/demo.gif" alt="The island opens and moves between music, weather, calendar, colour and AirPods" width="800"></p>

## What makes it different

**It snows on your Mac.** Eleven kinds of weather for the desktop, or the real one outside. Snow settles on the outline of your windows and icons and rides along when the Dock magnifies.

<p align="center"><img src="docs/images/snow.png" alt="Snow and icicles on a Dock, with a seagull in a scarf" width="840"></p>

**Works without a notch.** Any Mac with macOS 12, Intel included. It is built and measured on a 2013 iMac: 0.1–0.2 % of one core at rest, around 15 % while it rains or snows.

**Keeps to itself.** No telemetry, no account, no ads. [What Island can and cannot see](PRIVACY.md).

## Inside the island

| | |
|:---:|:---:|
| <img src="docs/images/card-media.png" alt="Music page"><br>**Now playing.** Music, Spotify and browser players | <img src="docs/images/card-weather.png" alt="Weather page"><br>**Weather.** Now and by the hour |
| <img src="docs/images/card-calendar.png" alt="Calendar page"><br>**Calendar and reminders.** Type "15:30 Meeting" to add | <img src="docs/images/card-color.png" alt="Colour page"><br>**Colour.** Pick any pixel, get eight codes, tones and contrast |
| <img src="docs/images/card-airpods.png" alt="AirPods page"><br>**AirPods.** Left, right and case, one by one | <img src="docs/images/card-tools.png" alt="Tools page"><br>**Tools.** Recording, mirror, memory, keep awake |

Also inside: a **timer**, a **shelf** for files with AirDrop, **clipboard history** and **notifications** (both off until you want them).

## And around it

<img src="docs/images/card-ring.png" alt="The shortcut ring with a half ring of options" width="420" align="right">

- **Shortcut ring** around the pointer, with your own actions and apps
- **Screen recording** of a screen, window, app or area, with pause and stop on the island
- **Voice control:** say "Hey Island", or a name you choose
- **Full-screen mirror** with light and zoom
- **Eject key:** once hides the island, twice opens the menu
- **Sounds** that are computed, not recorded: water, bell or wood
- Animation speed, spring, size and sounds are all yours to set

<br clear="right">

| Shortcut | | Shortcut | |
|---|---|---|---|
| `⌃⌥I` | Open, close | `⌃⌥C` | Shortcut ring |
| `⌃⌥K` | Start, stop recording | `⌃⌥V` | Voice |
| `⌃⌥D` | Pause recording | `⌃⌥M` | Mirror |
| `⌃⌥P` | Clipboard | `⌃⌥H` | Hide, show |

All of them can be changed.

## Install

1. [Download Island.zip](https://github.com/semihakyz-lab/Island/releases/latest/download/Island.zip) and open it. You get one file, **Island Kurulum** (Turkish for "Island Setup").
2. Open it. **macOS will stop you the first time**, because Island is not notarised by Apple yet. If you trust it, go to **System Settings › Privacy & Security**, scroll down and press **Open Anyway**. On macOS 14 and earlier you can also Control-click the file and choose **Open**. The **[illustrated guide](https://semihakyz-lab.github.io/Island/?l=en)** shows each step and opens the right settings page for you.
3. Press **Install**.

**Remove** in the same file deletes everything again, permissions included.

<details>
<summary><b>Buttons for browser players do not work?</b></summary>

New in 1.4, so please [tell us](https://github.com/semihakyz-lab/Island/issues/new/choose) about sites that misbehave. Press **Allow** on the music page. For title, picture and scrubbing the browser needs one more switch:

- **Chrome, Edge, Brave and others:** View › Developer › Allow JavaScript from Apple Events
- **Safari:** Settings › "Show features for web developers", then "Allow JavaScript from Apple Events"

The switch applies to every app you gave Automation access. Without it, play and pause still work through the media key, with Accessibility access. Firefox works that way only.
</details>

<details>
<summary><b>Which languages?</b></summary>

English, Türkçe, Deutsch, Français, Español, 简体中文, 日本語, 한국어. Found an odd sentence? Open an issue.
</details>

<details>
<summary><b>Is it open source?</b></summary>

No. Island is free to use, and its source is not public. See the [license](LICENSE).
</details>

## Support Island

Island is free and made by one person. A ⭐ helps other people find it, and an [idea or a bug report](https://github.com/semihakyz-lab/Island/issues/new/choose) makes it better.
<!-- SPONSOR: put this line back once https://github.com/sponsors/semihakyz-lab is live
<p><a href="https://github.com/sponsors/semihakyz-lab"><img src="https://img.shields.io/badge/Sponsor-Island-DB61A2?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="Sponsor Island"></a></p>
-->

---

<sub>Weather data by [Open-Meteo.com](https://open-meteo.com) (CC BY 4.0). Pictures show the app with sample content on a drawn background. Island is not affiliated with Apple, Google, Spotify or Pantone; their names and marks are theirs. See [NOTICE](NOTICE).</sub>
