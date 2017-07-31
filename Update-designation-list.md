# This process updates the client designation list
[Files used in this process](https://github.com/nwilz/SQL/pull/1/files)

## update.BAT
This batch file runs each process automatically 

## update_clientupdate_prepare.sql
The query deletes the data in the temporary table the new designation list will be loaded into, it is ran by the batch file

## update.ctl
This control file will upload the new designation list into the temporary table, it is ran by the batch file

## update active.sql
This query will update the active designations

`insert into campus.desig_codes(DESIG_GROUP,DESIG_CODE,SHORT_DESCRIPTION,LONG_DESCRIPTION,ACTIVE,CLIENT_ID,GROUP_DISPLAY_NAME)`

`select 21 as DESIG_GROUP,  interface_id_number as DESIG_CODE, misc2 as SHORT_DESCRIPTION, 'DEVC-GIFTR' || misc1 as LONG_DESCRIPTION,`
`decode(match1,'Active',1) as ACTIVE,`
`--null as SCHOOL_CODE, null as ROWDATE,`
`2 as CLIENT_ID, 'UDEL18' as	GROUP_DISPLAY_NAME`

`from UDEL18.client_update`
`where match1 = 'Active' and match2 = 'R'`
`and interface_id_number not in(select desig_code from campus.desig_codes where group_display_name = 'UDEL18');`

This query inserts any missing designations into the project

`update campus.desig_codes set active = 1`
`where active = 0 and group_display_name = 'UDEL18'`
`and desig_code in(select interface_id_number from UDEL18.client_update where match1 = 'Active' and match2 = 'R');`

This query updates any existing designation in the project to be active, that are inactive and should not be

## update inactive.sql

`update campus.desig_codes set active = 0`
`where group_display_name = 'UDEL18' and active = 1`
`and (desig_code not in(select interface_id_number from UDEL18.client_update)`
`or desig_code in(select interface_id_number from UDEL18.client_update where match2 <> 'R'))`
`and desig_code <> 'OTHER' and desig_code <> '00UD0006';`

This query updates any designations that are active that should be inactive