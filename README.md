# Lapin Explorer

File Explorer for [Lapin UX](https://github.com/znraznra/lapin-ux): a fork of
[COSMIC Files](https://github.com/pop-os/cosmic-files) with a familiar command bar,
Home and Gallery, a details pane and Open/Save dialogs that match the rest of
Lapin UX. It is a set of patch files on top of one pinned COSMIC Files commit.

Inside a Lapin UX session it looks and behaves like Lapin's own Explorer. In
COSMIC's own session it behaves like stock COSMIC Files.

## Layout

- `cosmic-files.commit`: the COSMIC Files commit the patches are made against.
- `patches/dialog/`: the file-dialog footer, applied first.
- `patches/explorer/`: the Explorer series, applied in glob order.
- `apply-patches.sh`: applies both series to a COSMIC Files checkout at that commit.
- `PKGBUILD`: builds the `lapin-explorer` package (replaces `cosmic-files`).

## Build

Lapin UX builds and installs this package itself when you run its `install.sh`.
To build it on its own:

```bash
makepkg -s
```

To check that the patches apply without building:

```bash
git clone https://github.com/pop-os/cosmic-files ~/src/cosmic-files
git -C ~/src/cosmic-files checkout "$(cat cosmic-files.commit)"
./apply-patches.sh ~/src/cosmic-files
```

## Updating the pin

Rebase the patches onto the new COSMIC Files commit, regenerate them with
`git format-patch`, update `cosmic-files.commit`, and run `apply-patches.sh`
on a fresh checkout. Lapin UX checks that its own COSMIC Files pin matches
this file before it builds the file-dialog portal.

## License

GPL-3.0-only, the same as COSMIC Files. See [LICENSE](LICENSE).
The patches modify COSMIC Files from the pop-os project.
