# Flight Test Wargaming Log

The weekly flight test log, tied to Linear. Pick your computer below.

## Windows

### [⬇ Windows Download](https://github.com/west-afk/wargaming-app-releases/releases/latest/download/Wargaming-Log-Windows-Download.exe)

1. Click the link above and run the file.
2. Windows may say "Windows protected your PC". Click **More info**, then **Run anyway**.
3. Follow the install steps.

## Linux

### [⬇ Linux Download (AppImage, recommended)](https://github.com/west-afk/wargaming-app-releases/releases/latest/download/Wargaming-Log-Linux-Download.AppImage)

1. Click the link above.
2. Make it runnable: right-click the file, choose Properties, then allow executing. Or run `chmod +x Wargaming-Log-Linux-Download.AppImage`.
3. Double-click to open. It updates itself.

**Pin it to the taskbar:** open the app, go to Settings, and click **Add to menu** under Pin to taskbar. Then find Flight Test Wargaming Log in your applications menu, right-click it, and choose Add to favorites or Pin. (If you use the .deb package below, it is already in your applications menu.)

Prefer a package? [Linux Download (.deb)](https://github.com/west-afk/wargaming-app-releases/releases/latest/download/Wargaming-Log-Linux-Download.deb) for Debian and Ubuntu. It needs a manual reinstall for each update.

## First time you open it: connect to Linear

The app asks for a **Linear personal API key**. This is a private password that lets the app read and update Linear as you. You make it yourself, and it takes about a minute. You need access to the Askari Defense workspace first.

1. Open Linear in your browser and sign in.
2. Click the workspace name at the top left, then **Settings**.
3. Go to **Security & access**. This link should take you there: `https://linear.app/askari-defense/settings/account/security`
4. Find **Personal API keys** and click **Create key**.
5. Name it "Wargaming Log". If it asks for permissions, leave the default (full access). A read-only key will not work.
6. Click **Create**, then **copy the key right away**. Linear shows it only once. If you lose it, just create another.
7. Go back to the Wargaming Log, paste the key into the "Connect to Linear" box, and click **Connect**.

Good to know:
- The key is yours alone. Anything the app creates in Linear shows as made by you.
- Never share it or post it in chat or email. If it leaks, delete it on the same Linear page and make a new one.
- The app stores it encrypted on your computer. You paste it once, and again only if you click **Sign out** in Settings.
- Don't see **Security & access** or **Create key**? Your Linear admin may have restricted API keys. Ask them to allow it.

## Updates

The app checks for updates on its own and shows "Restart to update" when a new version is ready. Settings shows your version and has a "Check for updates" button.

These links always give the newest version. Older versions are on the [Releases page](https://github.com/west-afk/wargaming-app-releases/releases).
