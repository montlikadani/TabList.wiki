## How to create a group?
# Alert!
**Someone could test it by setting up a couple of groups of 1..2..3 etc. and look at whether or not it is in the `order` (sort priority). If you have something to say, please write me somewhere.**

You can create a group by naming, for example, 1, 2, 3 etc., but numbering should be in order!

Full configuration: https://github.com/montlikadani/TabList/blob/master/groups.yml

## Player groups
       players:
         examplename:
           prefix: '&a<2>'
           suffix: '&6You!'
           sort-priority: 1 (sort priority on player list)

## Numbering
       groups:
         '1':
`The order counts!`

## Prefix
       groups:
         '1':
           prefix:
`Prefix, that display on the player list.`

## Suffix

       groups:
         '1':
           prefix: ''
           suffix:
`Suffix, that display on the player list.`

## Permission, which is important

       groups:
         '1':
           prefix: ''
           suffix: ''
           permission:
`IMPORTANT! Permissions should not be the same because they may have problems. No matter how the permission (permission.build) starts, just do not look similar to the others.`