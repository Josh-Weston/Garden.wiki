# List connected USB Devices

`ls /dev/tt*`

You can tell which belongs to the Arduino by running this command before the Arduino is plugged-in, and then after to see which device is added.

# Using Minicom

`sudo minicom -b 9600 -o -D /dev/ttyACM0`

This will open a minicom session on channel 9600 for our Arduino. You can reset and exit by hitting CTRL+A Z X