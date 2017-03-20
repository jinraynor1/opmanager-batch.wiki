# Supply devices

## Command
  php commands/supply-devices.php  

## Description
Currently it can add,delete, process business views from a file or input

## Options

<pre>
--add
Add the device


--business-views
 Process business view field


--debug
     Shows verbose output


--delete
     Delete the device, this is done before adding the file if needed


--file <argument>
     File location could be absolute or relative


--help
     Show the help page for this command.


--interfaces
     Discover interface of the device


--row <argument>
     String line to process like if it was csv


--threads <argument>
     Number of threads for this job


--type <argument>
     Required. Type must be one of (file or input)


--update
     Update the device

</pre>
  
## File format
<pre>
|-------------+-----------+-----------+---------------+-------------+---------+------------+---------------|
|     Ip      |   Name    |  Vendor   | BusinessViews |  Category   |  Type   | Monitoring |    Netmask    |
|-------------+-----------+-----------+---------------+-------------+---------+------------+---------------|
|  127.0.0.1  | localhost | Windows 8 | VISTA1;VISTA2 | MiCategoria | Mitipo  |     5      | 255.255.255.0 |
|-------------+-----------+-----------+---------------+-------------+---------+------------+---------------|
| 192.168.1.1 | gestornap |   Cisco   |    VISTA3     |   Server    | Mitipo2 |     15     | 255.255.255.0 |
|-------------+-----------+-----------+---------------+-------------+---------+------------+---------------|

</pre>
## Examples

 Add by file  

    [command] --type file --file ../yourfile.csv --delete --add --update --interfaces --business-views

 Add  specifying row

    [command] --type input --row "127.0.0.1,localhost,Windows 8,VISTA1;VISTA2,MiCategoria,Mitipo,5,255.255.255.0" --add
