## How to create a group?

You can create groups without limit, without writing a name in the first place of the section, but a number (**the order of the number is important**). For example:
```
groups:
  '1':
    prefix: ''
    suffix: ''
    permission: ''
  '2':
    prefix: ''
  ......
```
The next is that if you do not want a prefix or suffix format, simply set it as follows:
```
  '1':
    prefix: ''
    suffix: ''
```
The next and most important thing is that the player gets the group format:
The permission setting is:
```
  '1':
    prefix: ''
    suffix: ''
    permission: 'groups.admin'
  '2':
    prefix: ''
    suffix: ''
    permission: 'groups.mod'
```
In this case, there is no similarity and do not be left behind. If it is similar or does not exist, problems may arise.

Setting
---

Full configuration: https://github.com/montlikadani/TabList/blob/master/groups.yml

### Player groups
       players:
         examplename:
           prefix: '&a<2>'
           suffix: '&6You!'
           sort-priority: 1 (sort priority on player list)

### Numbering
       groups:
         '1':
`The order of numbers is important!`

### Prefix
       groups:
         '1':
           prefix:
`Prefix, that display on the player list.`

### Suffix

       groups:
         '1':
           prefix: ''
           suffix:
`Suffix, that display on the player list.`

### Permission, which is important

       groups:
         '1':
           prefix: ''
           suffix: ''
           permission:
`IMPORTANT! Permissions should not be the same because they may have problems. No matter how the permission (permission.build) starts, just do not look similar to the others.`