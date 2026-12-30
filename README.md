# finder

A simple file manager for Intel Macs.

## Needs

- Intel Mac (x86_64)
- macOS 26
- Xcode 26 (only to build it yourself)

## Build on GitHub

1. Open **Actions** → **Build finder** → **Run workflow**.
2. When it finishes, open the run and download **finder**.
3. Unzip it and move `finder.app` to Applications.

If macOS blocks it, go to **System Settings** → **Privacy & Security** and allow it.

## Build on your Mac

```bash
scripts/build.sh release
```

The app is saved to `build/finder.app`.

## Notes

- It runs next to Apple's Finder and does not replace it.
- Auto-updates are off.
- Apple Intelligence features are not available on Intel.
- Some menus still say "Strata Files".

## Credits

Based on [Strata Files](https://github.com/cristipufu/strata-files) by Cristian Pufu, under the [MIT License](LICENSE).
