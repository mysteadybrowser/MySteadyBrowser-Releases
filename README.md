# MySteadyBrowser

MySteadyBrowser is a desktop browser built with Electron. Run it with `npm.cmd start` to use its native in-app browser tabs. The Windows installer registers the `mysteadybrowser://` app link, so sites that cannot be embedded in the restricted `index.html` preview can be opened in a MySteadyBrowser tab. Your system may ask you to confirm opening the installed app. In the Electron app, regular links navigate in the current tab and popups open in a new in-app tab. Enter a web address or a search in the address bar or home search box. Bare domains use HTTPS; `localhost` and IP addresses with optional ports use HTTP by default, which supports local development servers.

## Run

Install Node.js 20 or newer, restart VS Code so it can find Node, then run these commands from the project folder in PowerShell:

```powershell
npm.cmd install
npm.cmd start
```

To build the Windows installer, run `npm.cmd install` and then `npm.cmd run dist:win`. The installer is written to `release`, creates a Start Menu entry and a desktop shortcut, and does not create a taskbar pin. After installation, find MySteadyBrowser in Start and choose **Pin to Start** if you want it on Start.

## Publishing downloads and updates

The source repository can stay private. Public downloads and installer updates are published to the separate public, binaries-only GitHub repository `mysteadybrowser/MySteadyBrowser-Releases`. Create that repository with public visibility, then add a `RELEASES_GH_TOKEN` Actions secret to the private source repository. The token must have permission to publish releases in the public downloads repository. Push a version tag matching `package.json`, for example `v1.0.3`, to run the Windows release workflow. It publishes the versioned installer, portable app, and update metadata, plus stable `*-latest-x64.exe` links. The public download page links directly to those stable downloads.

For a local Windows build without publishing, run `npm.cmd run dist:win`. The installer edition checks for updates at launch and asks before downloading and installing; the portable edition must be updated by downloading it again. Windows code signing is recommended before public distribution. Never put the release token in the app, website, or source files.

Use the back, forward, and reload controls to navigate, and press Ctrl+L to focus the address bar. Video and audio autoplay is enabled; use the music-note button to mute or unmute the active tab. Websites must ask before using your camera or microphone.

Search supports Web, Images, Videos, and Maps. In Settings, choose MySteadyBrowser Search (powered by Bing), Google, DuckDuckGo, Bing, Yahoo, Brave, Ecosia, or Startpage. Category shortcuts are available where each provider supports them. Choose Light, Dark, or Match system for the browser appearance. Fast mode disables MySteadyBrowser's decorative animations and transitions; it does not speed up websites or network connections. Settings are drafts until you select **Apply**; closing the dialog without applying discards its changes. Search engine, appearance, Fast mode, AI model, and ad-block preferences are saved locally. The OpenAI API key is kept only for the current app session. MySteadyBrowser does not provide stealth features to evade website, network, or organization restrictions.

Browsing history, bookmarks, saved searches, tab groups, Focus timers, cookies, and site storage are kept only in memory and cleared when MySteadyBrowser closes; the web cache is disabled. Bookmarks and favorite searches can be renamed from the new-tab page, and saved searches show the selected provider's icon. Back and forward navigation work during the current session. Websites, search providers, and network providers may still log requests; MySteadyBrowser cannot control their servers. New-tab pages include shooting-star and firework animations, with reduced-motion preferences respected.

## MySteady tools

- **MySteadyShield** warns before navigation to addresses with common risk signals, such as public HTTP pages, public IP addresses, encoded domains, or embedded login details. These heuristics are not a reputation service and cannot guarantee that a site is safe. Its optional ad blocker uses a built-in local list of common advertising and tracking domains; the list is not automatically updated and no filter-list service is contacted.
- **MySteadyFocus** blocks new navigations to YouTube, TikTok, Instagram, Facebook, X, Reddit, Twitch, Netflix, and Pinterest for a 25-minute session. Already-open sites are not closed automatically.
- **Tab Groups** lets you create named, colored groups, collapse them in the tab strip, and assign open tabs. Groups and assignments last only for the current app session.
