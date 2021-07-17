# Description

This module configures the screens.

# Configuration

This module is configured through the `screen` field with the following parameters:

| Name                      | Description                                           | Type   | Default                     |
|:--------------------------|:------------------------------------------------------|:------:|:----------------------------|
| `tasklist`                | behavior. set to 'windows' group similar clients      | string | 'default'                   |
| `dpi`                     | set explicit dpi for every screen                     | int    | nil                         |
| `auto_dpi`                | enable automatic calculation of the screen DPI        | bool   | true                        |
| `wallpaper`               | path to your wallpaper or 'xfconf-query' to use xconf | string | nil                         |