<div align="center">

# Raia Vault

**A privacy-focused password generator, strength checker, and local vault that runs in your browser.**

Create, check, and store passwords on your own device. No account, no server.

<br />

<a href="https://hajir.is-a.dev/raia-vault">
  <img src="https://img.shields.io/badge/Live_Demo-hajir.is--a.dev-3B82F6?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Open the Raia Vault live demo" />
</a>
<a href="https://hajir.is-a.dev/support">
  <img src="https://img.shields.io/badge/Support_the_Project-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black" alt="Support Raia Vault" />
</a>

<br />

<img src="https://img.shields.io/badge/Version-1.2.5-blue?style=flat-square" alt="Version 1.2.5" />
<img src="https://img.shields.io/badge/Status-Active-success?style=flat-square" alt="Status: active" />
<img src="https://img.shields.io/badge/License-
CC0-1.0-yellow?style=flat-square" alt="
CC0-1.0 License" />

<br />

<img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5" />
<img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS3" />
<img src="https://img.shields.io/badge/JavaScript-Client_Side-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="Client-side JavaScript" />
<img src="https://img.shields.io/badge/GSAP-3.12.5-88CE02?style=flat-square" alt="GSAP 3.12.5" />
<img src="https://img.shields.io/badge/Privacy_First-Local_Processing-8B5CF6?style=flat-square" alt="Privacy-first local processing" />

</div>

> [!WARNING]
> Raia Vault stores vault data in browser `localStorage` without encryption. Do not use it as a replacement for a professional, audited password manager for highly sensitive accounts.

## Features

- **Password generator** with four modes:
  - **Random:** letters, numbers, and symbols, from 4 to 128 characters.
  - **Pronounceable:** easy-to-say passwords, with optional capital letter and number.
  - **Passphrase:** 3 to 12 words, with a custom separator, optional number, and capital letters.
  - **PIN:** 4 to 12 digits, with options to avoid repeats and number sequences.
- **Strength analysis:** a five-level rating, entropy in bits, estimated crack time, and character breakdown.
- **Local vault:** save, reveal, copy, and delete entries. Export them as CSV.
- **History:** the last 20 generated passwords, with one-click copy.
- **Languages:** English and Bahasa Indonesia. Your choice is saved in the browser.
- **Accessible:** keyboard navigation, visible focus styles, reduced-motion support, and 44 by 44 pixel touch targets.
- **Responsive:** works on phones, tablets, and desktops.

## Demo

Try the live version at [hajir.is-a.dev/raia-vault](https://hajir.is-a.dev/raia-vault).

## Installation

### Use the hosted version

Open [hajir.is-a.dev/raia-vault](https://hajir.is-a.dev/raia-vault) in your browser.

### Run locally

The project has no build step and no dependencies. Keep `index.html`, `style.css`, `script.js`, and `i18n.js` in the same folder, then serve the folder with any static server:

```bash
# Python
python -m http.server 8000

# Node.js
npx serve .

# PHP
php -S localhost:8000
```

Open `http://localhost:8000` in your browser.

> [!NOTE]
> `i18n.js` must load before `script.js`. `index.html` already does this.

## Usage

**Generate a password**

1. Choose a mode in the Generator section.
2. Adjust the length or options.
3. Select **Generate password**.
4. Copy it, or select **Save** to send it to the vault form.

**Check a password**

1. Open the **Analyze** tab.
2. Type or paste a password.
3. Read the strength rating, entropy, and crack-time estimate.

**Save and manage vault entries**

1. Open the **Vault** tab.
2. Enter a website or app name and a password. The username is optional.
3. Select **Save to vault**.
4. Select an entry to show or hide its password. Use the buttons to copy or delete it.

**Export**

Select **CSV** in the Vault tab. The file contains plain text passwords, so store it safely and delete it when you no longer need it.

> [!WARNING]
> Avoid entering real passwords on shared or public devices. Clear the history and clipboard when you finish.

**Privacy**

All work happens in your browser. The app does not send your passwords anywhere. It uses `localStorage` for these keys: `raia_vault`, `raia_hist`, `raia_gc`, `raia_cookie`, and `raia_lang`. Clearing site data removes them. The page loads Google Fonts, GSAP, and the logo from external servers.

## Project Structure

```text
raia-vault/
├── index.html   Page structure, metadata, and structured data
├── style.css    Design tokens, layout, components, and responsive rules
├── script.js    Generator, strength analysis, history, vault, and motion
├── i18n.js      English and Indonesian interface text
├── README.md    Project documentation
└── LICENSE      
CC0-1.0 License text
```

## Contributing

Contributions are welcome.

1. Fork the repository and create a branch, for example `feature/your-feature`.
2. Make your change and test it in a modern browser.
3. Review changes to passwords, storage, the clipboard, or exports with extra care.
4. Open a pull request.

Please keep the app client-side. Do not add a server, analytics, or remote storage without discussing it first.

Do not com
CC0-1.0 real passwords, API keys, personal exports, screenshots that show credentials, or test data with real user information.

## License

Raia Vault is released under the 
CC0-1.0 License. See [LICENSE](LICENSE) for the full text.

## Credits

- Built by Haiere and HajirStudio.
- [GSAP](https://gsap.com/) for animations.
- [Sora](https://fonts.google.com/specimen/Sora), [Inter](https://fonts.google.com/specimen/Inter), and [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) from Google Fonts.

<div align="center">

<br />

<a href="https://hajir.is-a.dev/connect">Connect</a> · <a href="https://hajir.is-a.dev/support">Donate</a> · <a href="https://hajir.is-a.dev/raia-footer/privacy">Privacy</a> · <a href="https://hajir.is-a.dev/raia-footer/terms">Terms</a>

<br />

©2026 Muhaajir Made With Love

</div>
