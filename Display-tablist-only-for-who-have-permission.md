In order to display the tablist header and footer with permission, it is necessary to use `permissions` to display only to players who have permission.

Example
```yml
permissions:
  "tablist.2":
    header: "This is a header"
    footer:
    - "&cFooter!"
    - "&6TPS:&r %tps%"
```
In this example, which player has `tablist.2` permission, those players will see the set header and footer. You can specify any name for the permission name, whether it is a number or a simple name, but it should not be one that already exists.