# Pitch black for Kandev

Pitch black uses a true black background (`#000000`) across the workspace, editor, and terminal. Warm gray text (`#aaa7a3`), thin charcoal borders, and muted blue controls keep bright highlights to a minimum.

[Download Pitch black 1.1.2](https://github.com/kdlbs/kandev-theme-pitch-black/releases/download/v1.1.2/pitch-black-1.1.2.tar.gz) · [Checksums](https://github.com/kdlbs/kandev-theme-pitch-black/releases/download/v1.1.2/checksums.txt) · [View the palette](themes/black.json)

![Kandev’s desktop board with four columns of transit app tasks on a pure black background](screenshots/desktop-board.png)

## Install

1. Open **Settings → Preferences → Appearance** in Kandev.
2. Select **Import theme** and choose the downloaded `pitch-black-1.1.2.tar.gz` file. Leave it compressed.
3. Select **Review theme**, then **Install themes**.
4. In **Appearance**, choose **Pitch black** under **Color Theme** and select **Save changes**.

If you see **Pitch black** under **Browse themes**, you can start the review there and skip the download. Each browser remembers its own selection. You can switch themes without restarting Kandev.

## Conversations and code

![A Kandev task conversation showing a departures table and TypeScript syntax highlighting](screenshots/desktop-chat.png)

## On a phone

<p>
  <a href="screenshots/mobile-board.png"><img src="screenshots/mobile-board.png" width="32%" alt="Mobile backlog with repository labels and priority arrows"></a>
  <a href="screenshots/mobile-chat.png"><img src="screenshots/mobile-chat.png" width="32%" alt="A mobile conversation with a TypeScript code sample"></a>
  <a href="screenshots/mobile-appearance.png"><img src="screenshots/mobile-appearance.png" width="32%" alt="Mobile Appearance settings with Pitch black selected"></a>
</p>

The screenshots show a fictional transit project running in [Kandev](https://github.com/kdlbs/kandev).

## Package the theme

The [manifest](manifest.yaml) declares a single dark variant. The package contains color data only and requests no runtime permissions.

To rebuild the archive, run these commands from this repository with `KANDEV` set to the absolute path of a [Kandev checkout](https://github.com/kdlbs/kandev). The staging directory keeps the screenshots outside the archive.

```sh
stage=$(mktemp -d)
archive="$PWD/pitch-black-1.1.2.tar.gz"
cp -R manifest.yaml LICENSE themes "$stage/"
(
  cd "$KANDEV/apps/backend" || exit 1
  go run ./cmd/plugin-pack -dir "$stage" -out "$archive" &&
  go run ./cmd/plugin-package-verify --archive "$archive" \
    --expected-id pitch-black --expected-version 1.1.2 --expected-kind theme
)
```

[MIT License](LICENSE)
