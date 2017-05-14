For accessing GPIO from python [orangepi_PC_gpio_pyH3](https://github.com/duxingkei33/orangepi_PC_gpio_pyH3) can be used. Be aware that on PiZero, the STATUS_LED is not on PA15 but on PA17, therefore you will need to tweak ``mapping.h`` to change that.

See ``btn.py`` example in the ``misc`` folder.