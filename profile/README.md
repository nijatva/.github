<div align="center">

# Nijatva

**Android apps that work offline, show no ads, and never track you.**

No accounts. No cloud. No analytics SDK. Nothing leaves the phone unless you send it yourself.

[Website](https://nijatva.github.io) · [Apps](https://nijatva.github.io/apps.html) · [Architecture](https://nijatva.github.io/architecture.html)

</div>

---

## What this is

A suite of Android apps that each install alone and work alone — notes, files, photos, camera,
contacts, dialer, messages, browser, music, video, vault, launcher — built on one rule:

> **No ads. No tracking. Ever.**

Three apps use the network on demand — the browser, RSS and the store — and each one says so in
its own README. The rest never ask for the INTERNET permission at all.

## The apps

| | | | |
|---|---|---|---|
| **Launcher** | home, drawer, search | **Vault** | encrypted storage |
| **Notes** | notes with search | **Photos** | local photo library |
| **Files** | file manager, ZIP | **Camera** | capture, QR |
| **Browser** | offline-first browser | **Photo Editor** | crop, adjust, filters |
| **Contacts** | contacts | **Music** | local playback |
| **Dialer** | phone | **Video** | local playback |
| **Messages** | SMS | **Translate** | on-device translation |
| **AI** | on-device assistant | **Appstore** | installs from a signed index |

## How it is built

| | |
|---|---|
| **Language** | Kotlin for new apps, Java for the framework-only shared modules |
| **Dependencies** | deliberately few — the shared modules (`:signature`, `:contract`, `:hub`) have none |
| **Design** | one token set: 12 colour roles, three themes, four accents, radius 16/20/24 |
| **Quality** | every app: lint in CI, a UI token check, and an APK scan for banned SDKs |

## Where to start reading

| Repository | Why |
|---|---|
| **[nijatva-core](https://github.com/nijatva/nijatva-core)** | the shared modules: UI kit, IPC contract, hub provider |
| **[nijatva-launcher](https://github.com/nijatva/nijatva-launcher)** | the home screen and the Quick Settings shade |
| **[nijatva-vault](https://github.com/nijatva/nijatva-vault)** | AES-256-GCM storage with a signature-permission provider |
| **[nijatva-design](https://github.com/nijatva/nijatva-design)** | tokens, icons, and the validators that keep them honest |
| **[nijatva-qa](https://github.com/nijatva/nijatva-qa)** | how a release is checked before it ships |

## Contributing

Read [CONTRIBUTING.md](https://github.com/nijatva/.github/blob/main/CONTRIBUTING.md) first.

The most useful contributions right now:

- **Report a false privacy claim** — if an app says it does not do something and it does, that is a bug.
- **Testing** — `nijatva-qa` scans APKs for banned SDKs; more checks are welcome.
- **Translations** — Indian languages first, not as an afterthought.

---

<div align="center">

**Made in India · No ads · No tracking · Offline-first**

</div>
