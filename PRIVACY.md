# Privacy

cmd-v runs locally on your Mac.

It does not:

- Send data over the network
- Collect analytics
- Keep clipboard history
- Create accounts
- Use cloud sync
- Read your files outside its generated cache files

When the clipboard contains an image, cmd-v writes a generated PNG to:

```text
~/Library/Caches/cmd-v/ClipboardImages
```

That file exists so Finder can paste it with `Cmd+V`.

Each time cmd-v prepares a new image, it deletes generated files older than 24 hours and keeps at most 25. Because this only happens when a new image is prepared, older files can remain if you stop copying images. Uninstalling cmd-v does not delete the cache.

To delete the cache at any time:

```bash
rm -rf ~/Library/Caches/cmd-v/ClipboardImages
```
