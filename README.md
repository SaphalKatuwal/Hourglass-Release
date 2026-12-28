![The Hourglass logo](./hourglass.png)

# The Hourglass

The Hourglass is a free, private new tab extension for desktop Chrome, Microsoft Edge and Brave. See your life in weeks, track your age and keep your everyday shortcuts close. Created by [Saphal Katuwal](https://saphalkatuwal.com.np/).

[Official website](https://hourglass.saphalkatuwal.com.np/) · [Installation guide](https://hourglass.saphalkatuwal.com.np/installation) · [Privacy and help](https://hourglass.saphalkatuwal.com.np/resources#privacy)

**[Download Hourglass.zip · v1.4.0](https://github.com/SaphalKatuwal/Hourglass-Release/releases/download/v1.4.0/Hourglass.zip)** · [Release notes](https://github.com/SaphalKatuwal/Hourglass-Release/releases/tag/v1.4.0)

## Four perspectives

- **Age** shows a live nine-decimal age counter alongside your calendar age. Birth time and time zone are optional.
- **Progress** compares elapsed time with a lifespan you choose. A custom lifespan or population average serves as a reference for reflection, never a personal prediction.
- **Weeks** shows your lifetime as a calendar with one mark per week.
- **Now** shows progress through today, this week, this month and this year in your device’s time zone.

Choose Original, Essence, Cosmic, Memento or Chronos. Keep custom Favorites alongside native bookmarks, or use bookmarks alone.

## Verify and install

The v1.4.0 ZIP is 506,609 bytes. Run `Get-FileHash .\Hourglass.zip -Algorithm SHA256` in PowerShell and compare the result with the following SHA-256 digest before extraction.

```text
89f5c6623d2d5eab957130929a20727fbe2ecd07be5bac9768f7f4aa050d9b57
```

1. Extract the ZIP into a permanent folder. Keep this folder in place.
2. Enter `chrome://extensions`, `edge://extensions` or `brave://extensions` in the address bar.
3. Enable **Developer mode**, select **Load unpacked** and choose the folder containing `manifest.json`.
4. Open a new tab and complete setup. Confirm the new tab change if prompted.

## Privacy and backups

No account is required. Birth details, preferences and Favorites stay in your browser profile. Frequent site imports and bookmark access require optional permissions. Bookmark edits affect the browser’s own collection and can sync according to your browser settings.

Use **Settings & Personalization → Data & Privacy** to export or import a backup. Keep the unencrypted JSON private. It can include birth details and Favorites URLs. It excludes the browser’s native bookmarks and browsing history.

## Updates and support

Manual installations require manual updates. Export a backup, verify the new release, replace the contents of the same folder and select **Reload** on the extensions page.

[Report a problem](https://github.com/SaphalKatuwal/Hourglass-Release/issues) with your extension version, browser and steps to reproduce. Omit personal details, private URLs and backup files.
