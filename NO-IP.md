# WHY NO-IP?
NO-IP is a dynamic DNS client that automatically updates the DNS records of a public domain name. When using a non-business IP address (eg. a home address) there is no guarantee that the provider will not change your IP address. For this reason, we need a way to monitor the home IP address and send any updates to the DNS. NO-IP is a program that runs in the background and continuously checks to see if your IP address has changed. It pings the DNS at updates with any changes to your IP. Once set-up, NO-IP directs external traffic to your home IP address. For this reason, you need to ensure [[Port Forwarding]] is set-up on your router.

#How to use NO-IP
Sign-up for an account at NO-IP. You can choose to pay for a domain, or you can choose a free domain name. Once you have signed-up, download and install the NO-IP software. You will be prompted for your NO-IP username and password and asked to select a an update interval (needs to be at least 5 minutes).

To check the current status of NO-IP, use the following command:

    sudo /usr/local/bin/noip2 -S

#Start and Stop NO-IP
To start the service

    sudo /usr/local/bin/noip2

To stop the service (you need to know the process ID, this can be found by checking the status as per above)

    sudo /usr/local/bin/noip2 -K 1470


#Change interval
To change the interval to 5 minutes, use the 'U' command followed by the desired interval (in minutes).

    sudo /usr/local/bin/noip2 -U 5


#How to tell if NO-IP is working?
An easy way to check is to login to your No-IP account, click modify next to the hostname, set the IP address of the hostname to 1.1.1.1. Then, restart the Update Client and see if it updates the hostname to your current IP address.