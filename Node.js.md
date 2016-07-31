# Why Node.js?
Node.js is a great runtime environment for Raspberry Pi because it is extremely lightweight on resources, but optimized to handle hundreds of requests across many node applications.

#How to use Node.js
    sudo apt-get install nodejs

To check whether Node.js is installed correctly, use these command lines:

    node --version
    npm --version

Node.js works in concert with [[NGINX]]. Node.js is one of the back-end servers that is listening for NGINX port-forwarding in order to perform back-end functionality. In this application, Node.js is the default back-end server. We want nginx to proxy requests via port 80 into Raspberry Pi's internally running application. In order to direct traffic specifically to the Node.js server, we need to setup a location block in nginx's configuration, like so:

    location /node {
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Host $http_host;
        proxy-set-header X-NginX-Proxy true;
        proxy_pass http:127.0.0.1:5000;
        proxy_redirect off;
    }

Notice how this location block is forwarding all port 80 requests on /node to port 5000 of the internal LAN. We will setup Node.js to listen for commands on port 5000.

#Installing packages
You can install packages to be accessible to individual applications, or globally so applications have access. Whenever you create a new application directory, you must use npm to initialize the application. This creates a configuration file and lets Node.js know that you want to install your application-specific packages (non-global) into this directory.

All global packages can be found at:

> /usr/lib/node_modules

#What is NPM
NPM stands for Node Packaged Manager. NPM is used for installing many ready to use applications and libraries, much like Python's PIP (Python Package Index). There are some packages made specifically for the Raspberry Pi (such as the voltage monitor).
