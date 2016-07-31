#Why Port Forwarding
Port forwarding allows you to direct external traffic to the appropriate devices on your LAN. In our examples, we are using Port Forwarding to direct traffic to our Raspberry PI.

#How to find local IP Address
Begin by finding the internal IP address of your Raspberry PI. This can be found by using the following command:

    ifconfig

The resulting information will show IP addresses for both wired and wireless connections (depending on which connections exist). Look for the following statement:

    inet addr: xxx.xxx.x.xx

The IP address is the internal address associated with the Raspberry PI. It is this address where we would like to forward our requests.

#How to configure router
Most routers will allow Port Forwarding. By default Port 80 is reserved for HTTP requests. For this reason, we will forward all Port 80 requests that our router receives to Port 80 on our Raspberry PI. This is accomplished simply by designating the external port to forward as Port 80, the internal IP address as the IP address of the Raspberry Pi, and the internal port to receive as Port 80 as well.