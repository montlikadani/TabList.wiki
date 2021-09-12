To use the custom object, first you should enable the `tablist-object-type.enable` option in tablist config. If this done, then change the `type` string to custom to enable this.

If you are done with this, find `object-settings.custom.custom-value` string, and give that placeholder you want to show in tablist.

If the placeholders does not work, so the plugin throws problems in console, make sure you installed the PlaceholderAPI plugin and installed that expansion you want to show (of required).

For PlaceholderAPI placeholders list and usage: https://github.com/PlaceholderAPI/PlaceholderAPI/wiki/Placeholders

Result of config:
```yml
tablist-object-type:
  enable: true

  type: custom

  object-settings:
    custom:
      custom-value: "%player_level%"
      refresh-interval: 15
```