# Custom monitors

## Command
  php commands/supply-custom-monitors.php

## Description
  Add custom monitors for a device

## Options

<pre>
--help
     Show the help page for this command.


--mode <argument>
     Required. Mode for list devices to be updated


--name <argument>
     Name of business view or device depending on mode selected


--threads <argument>
     Number of threads for this job


</pre>
  
## Examples

        Supply all custom monitors from al devices:
                 [command] --mode all-devices

        Supply custommonitors by business view:
                 [command]  --mode business-view --name my_business_view_1

        Supply interfaces from single device by name:
                 [command]  --mode single --name cisco_server_1

