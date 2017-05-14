GPIO settings can be configured in /boot/script.bin file use bin2fex and fex2bin utilities.

Fex file contains next records:
    
``port:<port><mux feature><pullup/down><drive capability><output level>``

where:

**port** is the port to configure (ie. PH15) 

**mux feature** is the function to configure the port for, mux 0 is as input, mux 1 as output

**pullup/down** is 0 = disabled; 1 = pullup enabled; 2 = pulldown enabled (only valid when port is an input) 

**drive capability** defines the output drive in mA, values are 0-3 corresponding to 10mA, 20mA, 30mA and 40mA. 

 **output level** sets the initial output level for the port; 0 = low; 1 = high (only valid for outputs) 

The **pullup/down**, **drive capability** and **output level** can be set to **default** which means don't change. 

[Details](http://linux-sunxi.org/Fex_Guide)