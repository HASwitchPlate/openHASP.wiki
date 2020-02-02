# Frequently Asked Questions

- [The font looks tiny](#the-font-looks-tiny)
- [How to use Fontawesome icons?](#how-to-use-fontawesome-icons)

## The font looks tiny

The out-of-the box font is Unscii 8pt. The reason is this font takes up very little space in memory and on flash. This default font is just intended to get the device setup, then you can Upload your own .zi font.

- Open the Atom settings, and find the Packages tab
- Search for the `spell-check` package; you can find it under the Core Packages
- Open the settings for `spell-check`
- Append `text.md` to the list of grammars (make sure the scopes are comma-separated)
- Reload Atom to make sure the updated settings take effect

## How to use Fontawesome icons?

Upload another .zi file named fontawesome00.zi of the same point size as the normal text .zi font. e.g. If your custom font is arial24.zi, you should also add a fontawesome24.zi file.