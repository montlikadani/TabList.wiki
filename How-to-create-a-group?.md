Setting
---
Full configuration: https://github.com/montlikadani/TabList/blob/master/groups.yml

To create file you need to **enable** the `change-prefix-suffix-in-tablist.enable` boolean.

### How can I create a group?
You can create groups without limit, you can write anything for the group name.

**Example**
```
groups:
  mod:
    prefix: ""
    suffix: ""
    permission: ""
  '2':
    prefix: ""
  ......
```
The next is that if you do not want a prefix or suffix format, simply set it as follows:
```
  mod:
    prefix: ""
    suffix: ""
```
The next and most important thing is that the player gets the group format:
The permission setting is:
```
  mod:
    prefix: ""
    suffix: ""
    permission: "groups.mod"
  '2':
    prefix: ""
    suffix: ""
    permission: "groups.admin"
```

Other
---
### Player groups
       players:
         examplename:
           prefix: "&a<2>&6"
           suffix: "&a<2>"
           sort-priority: 1 (sort priority on player list)