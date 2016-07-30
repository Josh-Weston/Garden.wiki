# Why Nginx?
>Nginx is still the first choice in embedded devices for managing HTTP traffic as an extremely fast and lightweight reverse proxy server, ahead of apache. - Raspberry Pi 2 Server Essentials

>A proxy server is a go-between or intermediary server that forwards requests for content from multiple clients to different servers across the Internet. A reverse proxy server is a type of proxy server that typically sits behind the firewall in a private network and directs client requests to the appropriate backend server. A reverse proxy provides an additional level of abstraction and control to ensure the smooth flow of network traffic between clients and servers. - Nginx website

In this application, Nginx acts as a reverse proxy server for directing traffic to the Node.js backend server.

#How to use Nginx
    sudo apt-get install nginx

By default, Nginx serves pages from /usr/share/nginx/www, but most linus admins tend to more familiar with the location /var/www. It does not matter where you keep the files as long as you choose as convention and stick to it. The location of the files will be referenced in the configuration file.

Nginx uses the directory /etc/nginx/sites-available/ to store configuration files for virtual hosts. On starting up, it will check another directory /etc/nginx/sites-enabled/, and usually these files are symbolic links to the configuration files in sites-available. If a file exists there, it will load the configuration file.

>sites-available = All of the sites that are available

>sites-enabled = All of the sites that are currently enabled for accessing



