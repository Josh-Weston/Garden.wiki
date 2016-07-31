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

#How to set-up a new application
>cd /usr/lib/node_bin

>sudo mkdir volts

>cd volts

>sudo npm init //Creates the package.json

>touch index.js //Create the entry index.js file

Note: using init tells NPM where to find the application's modules. When the package.json file is created, a dependencies property will be created to show which modules are required:

    "dependencies": {
        "pi-volts": "^1.0.2"
    }

When you install modules after init has been called, you can add to the listed dependencies with the following command during module installation:

    npm install express --save

Otherwise, you can simply call init again.

#Installing packages
You can install packages to be accessible to individual applications, or globally so applications have access. Whenever you create a new application directory, you must use npm to initialize the application. This creates a configuration file and lets Node.js know that you want to install your application-specific packages (non-global) into this directory.

All global packages can be found at:

> /usr/lib/node_modules

For our installation, all applications can be found at:

> /usr/lib/node_bin

###How to install a global package

    sudo npm install express -g

###How to install an application specific package
Navigate to the directory of your application, then issue the following command.

    cd /usr/lib/node_bin/volts
    sudo npm install express

Notice the omission of the -g tag for global.

###How to uninstall a package

    sudo npm uninstall pi-volts

###How to update a package

    sudo npm update pi-volts

#What is NPM
NPM stands for Node Packaged Manager. NPM is used for installing many ready to use applications and libraries, much like Python's PIP (Python Package Index). There are some packages made specifically for the Raspberry Pi (such as the voltage monitor).

#What is the express library
Express is a library that facilitates RESTful communication. Express allows us to listen on a specific port for requests and to post appropriate responses.

#Creating index.js
This is a sample of an index.js file. Notice how everything is written in JavaScript, even though some of the underlying modules are written in C++.

    var http = require('http');
    var express = require('express');
    var app = express();
    var volt = require('pi-volts');

    //Express route for incoming requests (GET)
    app.get('/node/core/voltage/', function(req, res) {
        res.send(String(volts)):
    )};

    //Configure Express to listen on port 500
    app.listen(5000);

#Running index.js
We now simply need to tell Node.js to begin running the application and listen on port 5000 for requests from NGINX.
    node index.js

#Stopping index.js
In the command-line use `ctrl + c`.