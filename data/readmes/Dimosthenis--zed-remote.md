# Zed Remote

Browse a server beside [Zed](https://zed.dev), compare a file with your saved copy, and review changes before uploading them. If someone edited the same file on the server, the whole batch waits for your decision.

**macOS 14+ · Apple silicon and Intel · [Download the beta](https://github.com/Dimosthenis/zed-remote/releases/tag/v1.1.0-beta.2) · [MIT](LICENSE)**

[![A local theme edit and a different server edit in the side-by-side review window](docs/upload-review.jpg)](https://github.com/zed-industries/zed/discussions/68398)

[Watch the 66-second demo in the Zed discussion](https://github.com/zed-industries/zed/discussions/68398) · [Download the MP4](https://github.com/Dimosthenis/zed-remote/releases/download/v1.1.0-beta.1/Zed-Remote-Demo.mp4)

The demo uses a fictional WordPress site. Zed Remote is an independent community project, unaffiliated with Zed Industries. The Mac app opens in its own window beside the editor. It uses [Zed tasks](https://zed.dev/docs/tasks) and optional shortcuts.

## Install on your Mac

1. [Download the universal DMG](https://github.com/Dimosthenis/zed-remote/releases/download/v1.1.0-beta.2/Zed-Remote-1.1.0-beta.2-universal.dmg). The app includes its own Python runtime and runs without Xcode or a separate Python installation.
2. Open the disk image, drag **Zed Remote Community** into **Applications**, and eject the disk image.
3. Open **Zed Remote Community** from Applications and click **Show Zed Setup Files**. Keep the folder open for the [Zed setup](#connect-zed) steps below.

If you previously built the Community app from source, keep one active copy and update the commands in your existing tasks to use `/Applications`. Your Community profiles and upload history are shared between the two install methods.

## Build from source

For the source build, you need Swift 6, the Xcode command line tools, and Python 3.9 or later at `/usr/bin/python3`. This version uses Apple's Python installation.

```sh
git clone --branch v1.1.0-beta.2 https://github.com/Dimosthenis/zed-remote.git
cd zed-remote
/bin/sh Packaging/install.sh
```

If you downloaded the [source ZIP](https://github.com/Dimosthenis/zed-remote/releases/download/v1.1.0-beta.2/zed-remote-1.1.0-beta.2-source.zip), open the extracted folder in Terminal and run the last command.

The installer builds and signs a local copy at `~/Applications/Zed Remote Community.app`. It stops if that path exists. You keep control of your Zed settings. No host configuration or credentials are imported.

**Try it without a server.** Run this from the source folder after installing.

```sh
/usr/bin/python3 -I -B BridgeTests/sample_app.py
```

Select **Local Site**, expand `wp-content/themes/sample`, and double-click the PHP file. Try uploading the local change, then compare again. The sample uses a local OpenSSH file transfer process and temporary files. Quit the sample app to discard them.

## Connect Zed

Choose the examples that match your installation. **Show Zed Setup Files** in the disk image build opens the files for `/Applications`. The [source examples](examples) point to `~/Applications`. The app leaves your Zed settings untouched.

1. Open a local project root in Zed. Merge the objects from the matching `tasks.json` into the array in `~/.config/zed/tasks.json`. If the file is absent, use the whole example.
2. Optionally merge the bindings from `keymap.json` into `~/.config/zed/keymap.json` the same way. Keep any existing shortcuts you prefer. You can also use **task: spawn** and search for **Zed Remote**.
3. Run **Set up remote host**. Start with a staging site. Enter an SSH alias or a URL such as `sftp://dev@example.test/public`. Leave passwords out of URLs. Verify the server fingerprint with your host before accepting a new SSH key.
4. Confirm the local root and remote directory. Setup tests the connection and records the existing local files as a baseline. It sends no project files. To add another host to this project, run setup again and type **A**. Each destination keeps its own history.
5. Edit a file, run **Preview changed files**, then press **⌥S** to review. Check the destination and file list. The task includes eligible changes throughout the project, even changes made outside Zed.

| Shortcut | In Zed with the examples |
| --- | --- |
| **⌃⌥S** | Set up or switch a remote host |
| **⌃⌥R** | Browse the active host and confirm first use |
| **⌥S** | Save edited buffers and review changed files before uploading |

The separate **Upload changed files without routine confirmation** task sends eligible changes immediately when there are no conflicts. It stops at more than 25 changes. The example binds **⌥S** to **Review changed files**. Ordinary saves never trigger an upload.

## Browse and review

- **Return** compares a saved local file on the left with its remote copy on the right. **⌘↑** and **⌘↓** move between changes. Previews support UTF-8 text up to 2 MiB, 16,000 lines and 16,000 characters per line.
- **⌘F** filters loaded items and **⌘R** refreshes. **⌘D** downloads a separate copy under `~/Downloads/Zed Remote Community/`. You can also drag a file to Finder.
- **⌥S in the companion** reviews the selected file or changed files under a folder. Drag a new local file into its matching folder to include it. The companion reads saved files only and limits uploads to 25 files per review.
- **Content** compares the server with the last recorded copy and the local edit. **Timestamp & size** adds metadata checks where available. Switch modes using the gear or **Choose upload conflict check**.
- **View Changes** opens the comparison. **Cancel** stops the batch before any upload. **Approve & Next** steps through conflicts. **Approve All** authorizes every remaining conflict and sends the **entire** listed batch, including files without conflicts. Approval expires with the review.
- Files are verified and recorded individually. A connection failure can leave part of a batch live. Preview again before retrying. Keep an independent backup of important files.

## Hosts and limits

| Connection | Requirements |
| --- | --- |
| SFTP | OpenSSH with the SFTP v3 subsystem. A good starting point for shared hosting. |
| SSH | Shell access and remote Python 3 for the editor upload task. Browsing and companion transfers use SFTP. |
| FTPS | A trusted server certificate. Explicit TLS by default, implicit TLS on port 990. Browsing needs MLSD with sizes. |
| FTP | Unencrypted. The app asks you to type `FTP` for each connection. Prefer SFTP or FTPS. |

The scanner uses [built-in exclusions](Bridge/deploy.py), independent of Git. A WordPress root limits uploads to eligible paths under `wp-content/` and skips uploads, caches, and common backup directories. Other projects use the full mapped root. Hidden files, unapproved links and common secrets are excluded. Check every batch for sensitive files. There is no remote delete or automatic sync.

See [Security and storage](SECURITY.md) for what stays on your Mac, [Contributing](CONTRIBUTING.md) to run tests, and [Issues](https://github.com/Dimosthenis/zed-remote/issues) for feedback.
