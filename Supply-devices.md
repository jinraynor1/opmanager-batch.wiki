# Supply devices

## Command
  php commands/supply-devices.php  --help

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
  
## Examples

        Add by file  
                   php commands/supply-devices.php --type file --file ../archivo.csv --delete --add --update --discover --business-views

        Add  specifying row:
                   php commands/supply-devices.php --type input --row "127.0.0.1,localhost,Windows --add
