# Description:

This Module manages the wibars and desktop widgets.

# Configuration

The module is configured though the `decorations`field in `config.lua` and supports the following parameters:

| Name                      | Description                                           | Type   | Default                     |
|:--------------------------|:------------------------------------------------------|:------:|:----------------------------|
| `desktop`                 | select desktop elements ('arcs')                      | string | nil                         |
| `desktop_widgets_visible` | show / hide desktop widgets                           | bool   | true                        |
| `arc_widgets`             | widgets to be added to the desktop pop up             | array  | {'cpu', 'mem', 'fs', 'vol'} |
| `wibar`                   | select wibar configuration ('default' or 'dual')      | string | 'default'                   |
| `wibar_widgets`           | widgets to be added to the wibar                      | array  | {'cpu', 'mem', 'fs', 'vol'} |
| `widgets_args`            | configure widgets                                     | table  | {}                          |

# Widget Parameters

Some widgets (`weather`, `temp`, `net`) require additional configuration.
The parameters for each widget are stored in the table at key `widgets_args`.

A example configuration is shown in the following listing:

```lua
widgets_arg = {
    weather = {
        -- Your city for the weather widget
        city_id = '2643743',
        app_id = '4c57f0c88d9844630327623633ce269cf826ab99'
    },
    temp = {
        -- Set resource for temperature widget
        thermal_zone = 'thermal_zone0'
    },
    net = {
        -- Network interface
        net_interface = 'eth0'
    }
}
```

The following table gives an overview of all widget parameters:

| Name            | Description                                                                                                    | Type   |
|:----------------|:---------------------------------------------------------------------------------------------------------------|:-------|
| `city_id`       | open weather map id of your city. Find it here: https://openweathermap.org/find?q=                             | string |
| `app_id`        | open weather map API key. Sign up here: https://home.openweathermap.org/users/sign_up                          | string |
| `thermal_zone`  | resource for temperature widget: https://vicious.readthedocs.io/en/latest/widgets.html#vicious-widgets-thermal | string |
| `net_interface` | network interface to monitor: https://vicious.readthedocs.io/en/latest/widgets.html#vicious-widgets-net        | string |
