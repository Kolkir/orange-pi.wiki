1. To attach a button connect GRD with some Pin
2. If Pin is already used update ``/boot/script.bin``. For PA18 - disable tw10 in the next section:
            [gpio_power_key]
            key_used = 1
            key_io = port:PG18<0><1><default><0>

3. Reboot
4. Use ``acpi_listen`` command to check that button works
5. Run next commands:

            echo -e 'event=button/power\naction=/etc/acpi/check-and-shutdown.sh' >/etc/acpi/events/powerbtn
            echo -e '#!/bin/bash\nshutdown -h now' >/etc/acpi/check-and-shutdown.sh
            chmod 755 /etc/acpi/check-and-shutdown.sh 

6. Reboot