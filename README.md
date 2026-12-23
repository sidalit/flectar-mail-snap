<div align="center">

<img src="snap/gui/flectar-mail.png" alt="Flectar Mail logo" width="128" />

# Flectar Mail

**Email, calendars and contacts in a fast native client.**

[![flectar-mail](https://snapcraft.io/flectar-mail/badge.svg)](https://snapcraft.io/flectar-mail)
[![Base: core26](https://img.shields.io/badge/Base-core26-2C8C3C?logo=canonical&logoColor=white)](https://snapcraft.io/core26)
![Confinement: strict](https://img.shields.io/badge/Confinement-strict-2C8C3C)
[![Maintainer: sidaliteir](https://img.shields.io/badge/Maintainer-sidaliteir-2C8C3C?logo=snapcraft&logoColor=white)](https://snapcraft.io/publisher/sidaliteir)
![Architectures: amd64, arm64](https://img.shields.io/badge/Architectures-amd64%20%7C%20arm64-2C8C3C?logo=linux&logoColor=white)

[Getting Started](#getting-started) · [Configure](#configure) · [Limitations](#limitations) · [Build](#build) · [Support](#support) · [License](#license)

Unofficial snap packaging for [Flectar Mail](https://flectar.com), a native, offline-first email client for Gmail, Outlook and Microsoft 365, and IMAP, JMAP, CalDAV and CardDAV services.

</div>

---

## Getting Started

<a href="https://snapcraft.io/flectar-mail"><img alt="Get it from the Snap Store" src="https://snapcraft.io/en/dark/install.svg" width="180"></a>

```bash
sudo snap install flectar-mail
sudo snap connect flectar-mail:password-manager-service
```

Open Flectar Mail from your application menu and add an account. Passwords and sign-in tokens are kept in your desktop keyring, so connect `password-manager-service` before adding one. Gmail and Microsoft accounts sign in through your web browser.

## Configure

There are no `snap set` options. Use the application's Settings for accounts, notifications and appearance.

Mail, settings and caches stay under `~/snap/flectar-mail/current`. Flectar Mail can be chosen as the default email application for `mailto:` links, and its launch at login setting works through snapd's autostart support.

## Limitations

- Updates come through `snap refresh flectar-mail`. Turn off **Check for new versions** in Settings to hide the in-app notice about new downloads.
- OpenPGP is unavailable: the application uses the host's GnuPG, which the snap cannot reach.
- Spell checking includes English (US). Add other Hunspell dictionaries to `~/snap/flectar-mail/current/.config/enchant/hunspell`.
- Files must be in a normal folder under your home directory. Hidden folders directly under your home directory are not accessible.

## Build

```bash
git clone https://github.com/sidalit/flectar-mail-snap.git
cd flectar-mail-snap
sudo snap install snapcraft --classic
snapcraft pack
```

## Support

- **Installation or snap issues:** [open a packaging issue](https://github.com/sidalit/flectar-mail-snap/issues).
- **Application bugs:** first check that they also happen with the [official release](https://github.com/flectar/mail/releases), then report them [upstream](https://github.com/flectar/mail/issues).

## License

Snap packaging: [MIT](LICENSE). Flectar Mail is licensed under [AGPL-3.0-only](https://github.com/flectar/mail/blob/main/LICENSE). Flectar and Flectar Mail are trademarks of Flectar; see its [trademark policy](https://github.com/flectar/mail/blob/main/TRADEMARKS.md).
