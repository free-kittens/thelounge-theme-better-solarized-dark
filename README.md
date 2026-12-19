# Better Solarized Dark for The Lounge

The VS Code theme [Better Solarized Dark](https://github.com/ginfuru/vscode-better-solarized) by ginfuru, as a theme for [The Lounge](https://thelounge.chat), the self-hosted web IRC client.

![The Lounge with the Better Solarized Dark theme](screenshot.jpg)

- **Laid out like VS Code:** the chat has the editor's background, the channel list has the side bar's, and the selected channel looks like a selected file. The red cursor is there too.
- **Readable:** some Solarized accents are too dim for small text on this background. Orange, red, magenta, violet, blue and the comment grey are lightened until they reach a contrast of 4.5:1.
- **Nicknames** use the eight Solarized accents and a lighter version of each, 16 colours in all.
- **mIRC colours 0-15** are mapped to Solarized. Spoilers stay hidden until you select them.

Only colours change. Fonts, icons and layout are The Lounge's own. Tested with The Lounge 4.5.2.

## Install

Clone this repository on the machine that runs The Lounge, then install it from there:

```sh
git clone https://github.com/free-kittens/thelounge-theme-better-solarized-dark.git
thelounge install "file:$PWD/thelounge-theme-better-solarized-dark"
```

Restart The Lounge and pick the theme under **Settings > Appearance > Theme**. To make it the default for everyone, set `theme: "thelounge-theme-better-solarized-dark"` in `config.js`.

Or copy `theme.css` to The Lounge's `public/themes/` folder as `better-solarized-dark.css` and restart. The theme is then named `better-solarized-dark`.

## License

[MIT](LICENSE). The colours come from Better Solarized, also [MIT](LICENSE-better-solarized.txt), which builds on [Solarized](https://ethanschoonover.com/solarized/) by Ethan Schoonover.

This is not an official port.
