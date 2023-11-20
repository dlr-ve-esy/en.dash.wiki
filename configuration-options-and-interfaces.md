en.dash based dashboards can be configured (for framework level features) in three places.

# 1. the main configuration file 

This file can be found in the dashboard root [dashboard_config.json](./dashboard_config.json).
The file exposes framework level features to the dashboard designer and dashboard maintainer for customization. 
Features like the references section of the side bar can be switched on or off.

## what is the "dashboard_config.json"

This is an example for a "dashboard_config.json" file:

```json
{
    "dashboard_label": "Our nice dashboard",
    "enable_darkmode_toggle": true,
    "enable_references": true,
    "references_icon": "list",
    "sidemenu_icon": "layout-text-window-reverse",
    "data_path": null,
    "qrcode_url": "my fancy url",
    "qrcode_url_text": "click me",
    "logo_size": [
        150,
        100
    ],
    "tabs": [
        {
            "id": "tab0",
            "label": "Tab One",
            "icon": "bar-chart-line",
            "text": "Add your functions to the `'./tabs/tab_tab0.py'` file! :)",
            "display_enabled": false
        }
    ],
    "references": [
        "doi:3412242132312"
    ]
}
```

The exposed options are:

| option                 | mandatory? | default?                   | what it does                                                                                                                           |
|------------------------|------------|----------------------------|----------------------------------------------------------------------------------------------------------------------------------------|
| dashboard_label        | yes        |                            | the text displayed in the sidebar as the title of the dashboard                                                                        |
| enable_darkmode_toggle | no         | True                       | enable a toggle button under options in the sidebar to switch between light and dark mode for plots                                    |
| enable_references      | no         | True                       | enables a references section. The entries are defined under "references"                                                               |
| references_icon        | no         | list                       | sets the icon for the references sidebar entry. Valid icon values can be taken from this list [icons](https://icons.getbootstrap.com/) |
| sidemenu_icon          | no         | layout-text-window-reverse | sets the icon for the sidebar header. Valid icon values can be taken from this list [icons](https://icons.getbootstrap.com/)           |
| data_path              | yes        |                            | the path to the folder where the data files reside                                                                                     |
| qrcode_url             | no         | valid url                  | the url which should be rendered as a qrcode for the sidebar                                                                           |
| qrcode_url_text        | no         | descriptive text           | the text to be displayed below the qrcode for additional context or as an alt text.                                                    |
| logo_size              | yes        | [150, 100]                 | the default pixel size of the sidebar logo                                                                                             |
| tabs                   | no         | list of dictionaries       | containing tab configuration. For details please read below in the corresponding description.                                          |
| references             | no         | list of strings            | the references as strings. Markdown is fully supported for rendering.                                                                  |


Part of the above configuration is the tab configuration. The Tab configuration options are:

| option          | mandatory? | default?       | what it does                                                                                                                                                                                         |
|-----------------|------------|----------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| id              | yes        | tab0           | sets the id for this tab. This id must correspond to the name of the python file. So if the id here is tab0 then there needs to be a corresponding python file with name tab0.py in the tabs folder. |
| label           | yes        | Tab One        | the display label for the tab                                                                                                                                                                        |
| icon            | no         | bar-chart-line | the icon displayed on the tab entry in the sidebar. Can be any option from this list [icons](https://icons.getbootstrap.com/)                                                                        |
| text            | no         | empty string   | the text displayed on the top of the tab                                                                                                                                                             |
| display_enabled | no         | false          | if the text on the top of the tab is expanded or not on dashboard load                                                                                                                               |


# 2. the app driver file

This file is usually named "app.py" and also in the dashboard root [app.py](./app.py). 
The file contains limited hardcoded information, which is project specific and hence should be defined by the dashboard designer only.

# 3. plot specific configuration overrides

These are json files located in the "configurations" folder of the dashboard root.
Even as there are not imposed restrictions on how to name these files, it is still good practice and suggested to name the files like the corresponding plot functions they relate to. 
These files influence colors, labels, legend entries and similar plot features. 
The available options are governed by the support of the apache echarts library. An overview over all supported options can be found here on their webpage [apache echarts options](https://echarts.apache.org/en/option.html#title). 
The dashboard designer or dashboard maintainer can specify in these files options to influence the look and feel of the plot.
The dashboard designer can also exclude specific options from overriding in this manner (for example if the value of the title is data driven and based on the input data).
To specify options, one has to write a valid echarts-json format string into the corresponding json file.
These are then applied to the plot in question by en.dash.

One word of warning: typos or unknown options are silently ignored by echarts and javascript. This is a common praxis in web technologies and can not be prevented by en.dash from inside python. Hence it is recommended to check carefully the writing of your overrides if they are not working as intended.

