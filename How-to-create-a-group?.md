## How to create a group?
You can create a group by naming, for example, 1, 2, 3 etc., but numbering should be in order!

## Numbering
       groups:
         '1': - The order counts!

## Prefix
       groups:
         '1':
           prefix: - Maximum number of characters 16!

## Suffix

       groups:
         '1':
           prefix: ''
           suffix: - Maximum number of characters 16!

## Permission, which is important

       groups:
         '1':
           prefix: ''
           suffix: ''
           permission: - IMPORTANT! Permissions should not be the same because they may have problems. No matter how the permission (permission.build) starts, just do not look similar to the others.

Full groups:

       groups:
         '1':
           prefix: '&a[&cStaff&a]&6 '
           suffix: ''
           permission: tablist.staff