# spade-fs

Optional disk-storage server plugin for the [Spade SillyTavern extension](https://github.com/sennaikk5/spade).

Without this plugin, Spade data lives only in the browser. With it, Library files, memory, Description, settings mirror, and backups can be stored on SillyTavern's disk under `SillyTavern/data/_spade-fs/`.

## Install

This is a SillyTavern **server plugin**, not a browser extension. Do not install it through the Extensions screen. For a new Spade installation, install this plugin first, restart SillyTavern, and then install the Spade extension. The extension can run without this plugin, but then its data stays only in the browser.

1. On GitHub, choose **Code → Download ZIP** and extract the archive.
2. Create this folder if it does not exist:

   ```text
   SillyTavern/plugins/spade-fs/
   ```

3. Copy only `index.js` and `package.json` from the extracted archive into that folder:

   ```text
   SillyTavern/plugins/spade-fs/index.js
   SillyTavern/plugins/spade-fs/package.json
   ```

4. In `SillyTavern/config.yaml`, set:

   ```yaml
   enableServerPlugins: true
   ```

5. Restart SillyTavern.
6. Confirm the terminal shows:

   ```text
   [spade-fs] v2.3.1 loaded
   ```

Keep plugin backups outside `SillyTavern/plugins/`; otherwise SillyTavern may load an old copy too.

## Update

Replace `index.js` and `package.json`, then restart SillyTavern. Do not delete `SillyTavern/data/_spade-fs/` during an update.

## Security

Server plugins run with access to your machine. Only install plugins you trust and have inspected. Terminal and API messages are in English and are designed not to print your full data path, file contents, or API key.

## Uninstall

Remove `SillyTavern/plugins/spade-fs/` and restart SillyTavern. Delete `SillyTavern/data/_spade-fs/` only if you no longer want Spade's stored files, memory, and backups.

## License

No license has been granted yet. The repository is public for beta testing and feedback; reuse or redistribution requires the author's permission.
