# Discover interfaces

## Command
  php commands/discover-interfaces.php 

## Description
  Discover interfaces for a device

## Options

<pre>
--help
     Show the help page for this command.


-m/--mode <argument>
     Required. Mode for list devices to be updated


-n/--name <argument>
     Name of business view or device depending on mode selected


</pre>
  
## Examples

        Discover all interfaces from devices:
               [command]     --mode all-devices

        Discover interfaces by business view:
               [command]     --mode business-view --name my_business_view_1

        Discover interfaces from single device by name:
                [command]    --mode single --name cisco_server_1

