### Verify the current names of the disk

`SELECT`
    `name,`
    `path`
`FROM`
    `v$asm_disk`
`WHERE`
    `group_number = (`
        `SELECT`
            `group_number`
        `FROM`
            `v$asm_diskgroup`
        `WHERE`
            `name = '<DISK GROUP>'`
    `);`
     
### Shutdown the database
### Rename the disks using the below steps as sysasm

`alter diskgroup FRA dismount;`

`alter diskgroup FRA mount restricted;`

`alter diskgroup FRA rename disk 'DATA1' to 'FRA1';`

`alter diskgroup FRA rename disk 'DATA3' to 'FRA2';`

`alter diskgroup FRA dismount;`

`alter diskgroup FRA mount;`

### Start the database

### Verify the names again