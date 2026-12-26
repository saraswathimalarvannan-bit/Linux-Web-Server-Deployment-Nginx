# Project Report: Linux Web Server Deployment Using Nginx

## 1. Introduction

This project demonstrates the deployment of a web server using Nginx on an Ubuntu Linux virtual machine created using Oracle VirtualBox.

A custom HTML webpage was created and hosted using the Nginx web server. VirtualBox NAT port forwarding was configured to access the webpage from the Windows host machine.

## 2. Objective

The main objectives of this project are:

- To understand Linux server administration.
- To install and configure the Nginx web server.
- To create and host a custom HTML webpage.
- To understand the Nginx document root.
- To learn basic networking concepts.
- To access a Linux-hosted webpage from a Windows host machine.

## 3. Requirements

### Software Requirements

- Windows 11
- Oracle VirtualBox
- Ubuntu Linux
- Nginx Web Server
- curl
- Google Chrome

### Technologies Used

- Linux
- Nginx
- HTML
- Virtualization
- NAT Networking
- Port Forwarding

## 4. Project Environment

The project was implemented using the following environment:

- Host Operating System: Windows 11
- Guest Operating System: Ubuntu Linux
- Virtualization Platform: Oracle VirtualBox
- Web Server: Nginx
- Webpage: HTML

Ubuntu was installed inside VirtualBox as a virtual machine.

## 5. Implementation

### Step 1: Checking Network Configuration

The `ip addr` command was used to inspect the network interfaces and IP address of the Ubuntu virtual machine.

### Step 2: Installing Nginx

The Ubuntu package index was updated using `sudo apt update`.

Nginx was installed using:

`sudo apt install nginx -y`

The service status was checked using:

`sudo systemctl status nginx`

### Step 3: Creating the HTML Webpage

The Nginx document root directory was accessed:

`cd /var/www/html`

A custom webpage was created using:

`sudo nano index.html`

The webpage contained a heading and paragraphs describing the hosted web server.

### Step 4: Inspecting Nginx Configuration

The default Nginx configuration file was inspected using:

`cat /etc/nginx/sites-enabled/default`

The index directive was located using:

`grep -n "index" /etc/nginx/sites-enabled/default`

### Step 5: Testing Nginx Configuration

The configuration was tested using:

`sudo nginx -t`

The configuration was successfully validated.

The Nginx service was reloaded using:

`sudo systemctl reload nginx`

### Step 6: Testing the Web Server

The webpage was tested from Ubuntu using:

`curl http://localhost`

The HTML response was displayed successfully.

### VirtualBox Network Configuration

- Network Mode: NAT
- Port Forwarding: Configured
- Protocol: TCP
- Host Port: 8080
- Guest Port: 80

The port-forwarding configuration allows the host machine to access the Nginx web server running inside the Ubuntu virtual machine.
This allowed the Windows host machine to access the Nginx server running inside Ubuntu.

### Step 8: Accessing the Webpage

Google Chrome was opened on Windows.

The following address was entered:

`http://localhost:8080`

The custom webpage hosted by Nginx was displayed successfully.

## 6. Working Principle

When a user accesses the webpage through the Windows browser, the request is forwarded through the VirtualBox NAT port forwarding configuration to the Ubuntu virtual machine.

Nginx receives the HTTP request and serves the HTML file from its document root directory.

The browser then displays the webpage to the user.

## 7. Result

Successfully installed and configured Nginx on an Ubuntu Linux virtual machine.

Created and hosted a custom HTML webpage and accessed it from the Windows host machine using VirtualBox NAT port forwarding.

## 8. Security Considerations

- Avoid storing passwords and credentials in project files.
- Do not expose sensitive personal or system information.
- Use NAT networking for this local testing environment.
- Validate Nginx configuration before reloading.
- Review screenshots and documentation before uploading them to GitHub.

This project was developed for learning and local testing purposes.

## 9. Skills Gained

- Linux command-line operations
- Nginx installation and configuration
- Web server deployment
- HTML webpage creation
- Virtual machine management
- NAT networking
- Port forwarding
- Web server testing

## 10. Conclusion

This project provided practical experience in deploying a web server using Nginx on Ubuntu Linux.

It helped develop an understanding of Linux server administration, web hosting, virtualization, and basic networking concepts.