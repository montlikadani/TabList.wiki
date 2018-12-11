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
    prefix: ''
    suffix: ''
    permission: ''
    priority: 1
  '2':
    prefix: ''
  ......
```
The next is that if you do not want a prefix or suffix format, simply set it as follows:
```
  mod:
    prefix: ''
    suffix: ''
```
The next and most important thing is that the player gets the group format:
The permission setting is:
```
  mod:
    prefix: ''
    suffix: ''
    permission: 'groups.mod'
  '2':
    prefix: ''
    suffix: ''
    permission: 'groups.admin'
```
In this case, there is no similarity and do not be left behind. If it is similar or does not exist, problems may arise.

The following can be arranged by groups if 2 or more players are available on the server (This is still under test):
```
  mod:
    prefix: ''
    suffix: ''
    permission: 'groups.mod'
    priority: 2
  '2':
    prefix: ''
    suffix: ''
    permission: 'groups.admin'
    priority: 1
```
You can write the priority number back. If you do not want to sort the groups, remove them instantly.

Other
---
### Player groups
       players:
         examplename:
           prefix: '&a<2>&6'
           suffix: '&a<2>'
           sort-priority: 1 (sort priority on player list)