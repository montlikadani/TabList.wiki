To use the custom object, first you should change the `type` string to `custom` to enable this.

If you are done with this, find `object-settings.custom.value` string, and give that placeholder you want to show in tablist. It also supports [PlaceholderAPI](https://github.com/montlikadani/TabList/wiki/PlaceholderAPI-placeholders) placeholders.

For PlaceholderAPI placeholders list and usage: https://github.com/PlaceholderAPI/PlaceholderAPI/wiki/Placeholders

```yml
tablist-object-type:
  type: custom

  # The interval of refreshing this object.
  refresh-interval: 15

  object-settings:
    custom:
      value: "%player_level%"
```