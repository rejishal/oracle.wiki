
`select * from v$asm_disk order by group_number, disk_number;

SELECT
    name,
    path
FROM
    v$asm_disk
WHERE
    group_number = (
        SELECT
            group_number
        FROM
            v$asm_diskgroup
        WHERE
            name = 'FRA'
    );
     
DATA1	/dev/sdh
DATA3	/dev/sdg

alter diskgroup FRA dismount;
alter diskgroup FRA mount restricted;
alter diskgroup FRA rename disk 'DATA1' to 'FRA1';
alter diskgroup FRA rename disk 'DATA3' to 'FRA2';
alter diskgroup FRA dismount;
alter diskgroup FRA mount;`