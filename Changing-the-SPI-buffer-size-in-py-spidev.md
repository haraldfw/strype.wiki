For ~300 or less LEDs on a ws2812 strip you don't have to change the buffer size.

1. uninstall the current py-spidev installation: `sudo pip uninstall py-spidev`
1. clone the py-spidev git repo: `git clone https://github.com/doceme/py-spidev`
1. `cd py-spidev`
1. Now open the file `spidev_module.c` with vim or your preferred text editor
1. change the bufsize from the default **4096** to whatever you'd like. This is done by replacing all instances of **4096** with your desired size. There should be 4 instances of it.
1. Now run `setup.py` with the version of python you want to use it with: `sudo python3.6 setup.py install`

Sidenote: for a ws2812 strip you need ~4096 bits for every 300 LEDs. For my project I have 600 LEDs, so I bumped up the buffer size to **8192**.