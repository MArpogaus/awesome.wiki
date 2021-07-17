# Description

This module loads the theme and optionally overload some of its variables.

# Configuration

The module is configured though the `theme` field with the following parameters:

| Name                      | Description                                           | Type   | Default                     |
|:--------------------------|:------------------------------------------------------|:------:|:----------------------------|
| `theme`                   | theme to load                                         | string | 'default'                   |
| `overload`                | overwrite certain theme variables                     | table  | nil                         |

Themes are searched in the [awesome theme directory](https://awesomewm.org/doc/api/libraries/gears.filesystem.html#get_themes_dir), `~/.config/awesome/config/themes` and `~/.config/awesome/rc/themes`.
