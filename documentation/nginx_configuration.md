# Nginx Configuration Documentation

## 1. Introduction

Nginx is a web server used to serve web pages and handle HTTP requests.

In this project, Nginx was installed on an Ubuntu Linux virtual machine to host a custom HTML webpage.

## 2. Nginx Installation

Nginx was installed using the Ubuntu package manager.

Command:

    sudo apt install nginx -y

The installation provided the Nginx web server required to host the webpage.

## 3. Nginx Service Management

The Nginx service status was checked using:

    sudo systemctl status nginx

This command displays whether the Nginx service is active and running.

## 4. Nginx Document Root

The default Nginx document root directory used in this project was:

    /var/www/html/

The custom webpage was created inside this directory.

File location:

    /var/www/html/index.html

Nginx serves the webpage from its configured document root.

## 5. Nginx Configuration File

The default Nginx site configuration file was inspected using:

    cat /etc/nginx/sites-enabled/default

The index directive was located using:

    grep -n "index" /etc/nginx/sites-enabled/default

The index directive specifies the default files Nginx looks for when serving a directory.

The configuration included:

    index index.html index.htm index.nginx-debian.html;

## 6. Configuration Validation

Before reloading Nginx, the configuration was tested using:

    sudo nginx -t

This command checks the configuration syntax and reports whether the configuration test is successful.

## 7. Reloading Nginx

After validating the configuration, Nginx was reloaded using:

    sudo systemctl reload nginx

This applies configuration changes without completely stopping the service.

## 8. VirtualBox Network Configuration

The Ubuntu virtual machine used NAT networking.

A port forwarding rule was configured in VirtualBox with the following settings:

- Network Mode: NAT
- Protocol: TCP
- Host Port: 8080
- Guest Port: 80

This configuration allowed the Windows host machine to access the Nginx web server running inside the Ubuntu virtual machine.

## 9. Testing the Web Server

The Nginx server was tested from Ubuntu using:

    curl http://localhost

The HTML response was displayed successfully.

The webpage was also accessed from the Windows host machine using:

    http://localhost:8080

The custom webpage was displayed successfully in Google Chrome.

## 10. Security Considerations

- No passwords, API keys, or credentials are stored in this project.
- NAT networking was used for local testing.
- The port forwarding configuration uses localhost access.
- Configuration files were validated before reloading Nginx.
- This project is intended for learning and local testing, not production deployment.

## 11. Conclusion

Nginx was successfully installed and configured on Ubuntu Linux.

A custom HTML webpage was hosted using the default Nginx document root. The server was tested using curl and accessed from the Windows host machine through VirtualBox NAT port forwarding.