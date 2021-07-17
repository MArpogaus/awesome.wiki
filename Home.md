Welcome to the my awesome config wiki!



# Modules Overview

The Configuration is modularized into several Lua packages.

| Module                     | Description                                              |
|----------------------------|----------------------------------------------------------|
| [assets](assets)           | custom theme assets                                      |
| [behavior](behavior)       | controls the behavior of awesome                         |
| [bindings](bindings)       | configures the mouse and key bindings                    |
| [decorations](decorations) | manages wibar and desktop widgets                        |
| [layouts](layouts)         | manages layouts                                          |
| [menu](menu)               | configures the awesome and exit menu                     |
| [screen](screen)           | configures screens                                       |
| [tags](tags)               | defines tagnames                                         |
| [theme](theme)             | load theme and optionally overload some of its variables |

# Configuration

The modules can be define through the configuration file `config.lua` in your awesome configuration folder.

You can use the [provided template](https://github.com/MArpogaus/awesome/blob/dev/config.lua.tmpl) to create your initial configuration file:

```shell
cd $HOME/.config/awesome
cp config.lua.tmpl config.lua
```

The configuration file `config.lua` defines parameters like your default applications, modkeys, the look & feel of awesome, keybindings etc.
Every parameter has a reasonable fallback value defined in `rc/defaults.lua`.

> Without any configuration it should behave like the stock awesome rc.