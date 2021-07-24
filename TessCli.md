Tess-cli works with an argument system.

## Arguments list:

`-S`: Install a package
<br>
<br>
`-R`: Remove a package
<br>
<br>
`--theme`: Must be associated with `-S` or `-R`. It allows to specify the name of a theme package.
<br>
<br>
`--plugin`: Must be associated with `-S` or `-R`. It allows to specify the name of a plugin package.

## Examples
### Install a plugin
For this example, I install discord-rpc plugin.
```bash
tess-cli -S --plugin discord-rpc
```

### Install a theme
For this example, I install konsole theme.
```bash
tess-cli -S --theme konsole
```

### Install a plugin and a theme
For this example, I install discord-rpc plugin and konsole theme.
```bash
tess-cli -R --plugin discord-rpc --theme konsole
```

### Remove a plugin
For this example, I remove discord-rpc plugin.
```bash
tess-cli -R --plugin discord-rpc
```
