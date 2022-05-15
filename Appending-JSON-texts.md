With the release of TabList starting from v5.6.3 you will be able to parse and append [Raw JSON](https://minecraft.fandom.com/wiki/Raw_JSON_text_format#Content_types) or a simple [JSON](https://minecraft.fandom.com/wiki/JSON) text in header/footer including in group prefixes/suffixes.

A simple JSON text used in the group's prefix:
```yml
groups:
  admin:
    prefix: '["",{"text":"[","bold":true,"color":"gold"},{"text":"OWNER","bold":true,"italic":true,"underlined":true,"color":"dark_red"},{"text":"]","bold":true,"color":"gold"},{"text":" "}]'
```
This will results

![Untitled](https://user-images.githubusercontent.com/30026208/168481058-fa706565-0e6d-452d-bfb9-53c750a37740.png)

### Proper usage of JSON texts
To use JSON, you must start with `["",` and end with `]` so that the resource can read and parse plain json text from config. If these do not exist, only a plain json text will be displayed. [JSON Text Generator](https://minecraft.tools/en/json_text.php) helps you create json texts easily. If a JSON text does not appear as we expected, it may mean that the JSON text cannot be parsed and it contains invalid syntax(es).