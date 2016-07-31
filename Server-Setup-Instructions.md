# Why run a server?
Running your own server will allow you to collect and view information in a secure manner. It also allows for access to information without being connected to the LAN.

# Basic set-up instructions for this configuration
1. If Raspberry Pi is not using a [[Raspberry PI Static IP|static IP address]] (or a boot script has not been created), use `ifconfig` to find the current local IP Address of your Raspberry Pi.
1. Ensure [[Port Forwarding]] on your router is enabled and is being directed to the IP address retrieved above.
1. Start [[NO IP]].
1. Start [[NGINX]] and ensure proper location blocks are set-up.
1. Start [[Node.js]] application and ensure it is listening for the proper ports.