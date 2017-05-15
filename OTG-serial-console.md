If you power yours board not from OTG, you can use OTG port for serial console communication.
1. ``sudo su``
2. ``echo "g_serial" >> /etc/modules``
3. ``mkdir -p /etc/systemd/system/serial-getty@ttyGS0.service.d``
4. Add next 
   ```
   [Service]
   ExecStartPre=-/bin/sh -c "echo 2 > /sys/bus/platform/devices/sunxi_usb_udc/otg_role"
   ```
   lines to the file ``/etc/systemd/system/serial-getty@ttyGS0.service.d/10-switch-role.conf``.
5. ``systemctl --no-reload enable serial-getty@ttyGS0.service``
6. ``echo "ttyGS0" >> /etc/securetty``
7. reboot

[Source](https://oshlab.com/enable-g_serial-usb-otg-console-orange-pi-armbian)