First, create a JSON file, name it as follows: `the-name-of-the-theme.json`. The themes use defined color/elements keys.
<br>
**All colors must be enter in hexadecimal, rgb or rgba!**

Then create three dictionaries in your JSON named `terminal`, `app` and `theme` in `terminal` key, like that:
```json
{
    "terminal": {
        "theme": {}
    },
    "app": {}
}
```

## Theme keys
`foreground`: The terminal foreground color.
<br>
`background`: The terminal background color.
<br>
`black`: The shade of black used.
<br>
`blue`: The shade of blue used.
<br>
`cyan`: The shade of cyan used.
<br>
`green`: The shade of green used.
<br>
`magenta`: The shade of magenta used.
<br>
`red`: The shade of red used.
<br>
`White`: The shade of White used.
<br>
`yellow`: The shade of yellow used.
<br>
`brightBlack`: The shade of bright black used.
<br>
`brightBlue`: The shade of bright blue used.
<br>
`brightCyan`: The shade of bright cyan used.
<br>
`brightGreen`: The shade of bright green used.
<br>
`brightMagenta`: The shade of bright magenta used.
<br>
`brightRed`: The shade of bright red used.
<br>
`brightWhite`: The shade of bright white used.
<br>
`brightYellow`: The shade of bright yellow used.

## App keys
`textColor`: The default text color.
<br>
`tabActive`: The active tab color.
<br>
`tabInactive`: The inactive tab color.
<br>
`topBar`: The top bar color.
<br>
`background`: The settings background color.
<br>
`secondaryBackground`: The secondary settings background color.
<br>
`backgroundHover`: The background app hover color.
<br>
`buttonRadius`: The button radius percentage.
<br>
`appBackground`: The background of all panels except the terminals.
<br>
