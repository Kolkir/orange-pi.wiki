1. Configure some pin in /boot/script.bin and attach button
2. Update pin number in ``rebootd.c`` file, see WiripngPi-Zero ``gpio`` command for correct pin number
3. Compile ``rebootd`` and put binary to the ``/usr/sbin`` folder
4. Place ``rebootd.sh`` to the ``/etc/init.d`` folder and make it executable
5. Run ``sudo update-rc.d rebootd.sh defaults 97 03`` from the ``/etc/init.d`` folder

References:
* [How to start daemon](http://help.ubuntu.ru/wiki/start-stop-daemon)
* [How to start daemon at startup](https://askubuntu.com/questions/18802/how-to-correctly-add-a-custom-daemon-to-init-d) 