# Why Nginx?
>Nginx is still the first choice in embedded devices for managing HTTP traffic as an extremely fast and lightweight reverse proxy server, ahead of apache. - Raspberry Pi 2 Server Essentials

>A proxy server is a go-between or intermediary server that forwards requests for content from multiple clients to different servers across the Internet. A reverse proxy server is a type of proxy server that typically sits behind the firewall in a private network and directs client requests to the appropriate backend server. A reverse proxy provides an additional level of abstraction and control to ensure the smooth flow of network traffic between clients and servers. - Nginx website

In this application, Nginx acts as a reverse proxy server for directing traffic to the Node.js backend server.

#How to use Nginx
    sudo apt-get install nginx

By default, Nginx serves pages from /usr/share/nginx/www, but most linus admins tend to more familiar with the location /var/www. It does not matter where you keep the files as long as you choose as convention and stick to it. The location of the files will be referenced in the configuration file. So basically, build your site pages wherever you want, you will just need to reference them in the configuration file.

Nginx uses the directory /etc/nginx/sites-available/ to store configuration files for virtual hosts. On starting up, it will check another directory /etc/nginx/sites-enabled/, and usually these files are symbolic links to the configuration files in sites-available. If a file exists there, it will load the configuration file.

>sites-available = All of the sites that are available

>sites-enabled = All of the sites that are currently enabled for accessing

#Edit the configuration file
We need to create configuation files so NGINX knows how to handle incoming requests.

Create a new configuration file
`sudo touch /etc/nginx/sites-available/nginxhtml`
Go to /etc/nginx/sites-available/nginxhtml to edit the file.

This is a sample configuration file.

    server {
        listen 80 default_server;
        root /var/www/html/web;

        //main directory
        location / {
            index index.html;
        }

        //Forwarding to another port
        location /node {
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header Host $http_host;
            proxy-set-header X-NginX-Proxy true;
            proxy_pass http:127.0.0.1:5000;
            proxy_redirect off;
        }

        //Subdirectory
        location /sub {
            index index2.html
        }
    }

Note: You should reload nginx after each configuration change with the following command:

    service nginx reload

#Start and stop server
    sudo service nginx stop
    sudo service nginx start

Note: if you get "start failed", you can run the next command to test the configuration file, which will display any erros with details

    sudo nginx -c /etc/nginx/nginx.conf -t

Note: if you haven't created a symbolic link between the sites-available and sites-enabled folders you should do so now. `nginxhtml` is the configuration file for the site, no extension is used.

    cd /etc/nginx/sites-enabled
    sudo ln -s /etc/nginx/sites-available/nginxhtml
    sudo service nginx start

The "ln -s" portion of the command tells linux to make a symbolic link between the current directory and the configuration file found in sites-available. This is how nginx knows which sites are available to be served. Nginx will check sites-available for symbolic links and begin serving the corresponding pages.

#Frameworks
With Nginx up and running, there is a wide choice of frameworks or programming languages to choose from that will expose APIs to the HTML page. You can leverage the Nginx location blocks (virtual directories identified in the configuration file) to mix and match programming languages to delivery rich content to simple HTML pages using jQuery. Some of the options are:

* Python
* Node.js
* .NET and ASP.MVC
* PHP

For simplicity, we will use Node.js for this applicaiton.