# Linux Web Server Deployment Using Nginx

## 1. Project Overview

This project demonstrates the deployment of a web server using Nginx on an Ubuntu Linux virtual machine.

A custom HTML webpage was created and hosted using Nginx. VirtualBox NAT port forwarding was configured to access the hosted webpage from the Windows host machine.

This project provides practical experience with Linux server administration, web server deployment, and basic networking.

## 2. Project Objectives

- Install and configure the Nginx web server.
- Understand basic Linux server administration.
- Create and host a custom HTML webpage.
- Understand web server document roots and configuration files.
- Learn basic networking concepts, including NAT and port forwarding.
- Test web server functionality from both Linux and Windows.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Ubuntu Linux | Server operating system |
| Nginx | Web server |
| Oracle VirtualBox | Virtualization |
| Windows 11 | Host operating system |
| HTML | Webpage development |
| NAT | Virtual machine networking |
| Port Forwarding | Accessing the guest web server from the host |

## 4. Project Architecture

```text
Windows 11 Host Machine
        |
        | Browser: localhost:8080
        |
VirtualBox NAT Port Forwarding
        |
        | Host Port 8080 → Guest Port 80
        |
Ubuntu Linux Virtual Machine
        |
        |
Nginx Web Server
        |
        |
/var/www/html/index.html
        |
        |
Custom HTML Webpage
```

## 5. Implementation

1. Created an Ubuntu Linux virtual machine using Oracle VirtualBox.
2. Checked the virtual machine's network configuration.
3. Updated the Ubuntu package index.
4. Installed the Nginx web server.
5. Verified the Nginx service status.
6. Created a custom HTML webpage.
7. Configured the webpage in the Nginx document root.
8. Tested the webpage using the `curl` command.
9. Configured NAT port forwarding in VirtualBox.
10. Accessed the hosted webpage through a Windows web browser.

## 6.VirtualBox Network Configuration

- Network Mode: NAT
- Port Forwarding: Configured
- Protocol: TCP
- Host Port: 8080
- Guest Port: 80

The port-forwarding configuration allows the host machine to access the Nginx web server running inside the Ubuntu virtual machine.

The port-forwarding configuration allows the Windows host machine to access the Nginx web server running inside the Ubuntu virtual machine.

## 7. Testing and Verification

The Nginx service was checked using:

```bash
sudo systemctl status nginx
```

The Nginx configuration was validated using:

```bash
sudo nginx -t
```

The hosted webpage was tested from Ubuntu using:

```bash
curl http://localhost
```

Finally, the webpage was accessed from the Windows browser using:

```text
http://localhost:8080
```

The custom webpage was displayed successfully.

## 8. Security Considerations

- Avoid storing passwords, API keys, access tokens, or other credentials in project files.
- Do not upload personal information or sensitive system details.
- Use VirtualBox NAT networking for this local testing environment.
- Keep unnecessary services and exposed ports to a minimum.
- Validate Nginx configuration before reloading the service.
- Review screenshots and documentation before publishing them publicly.



## 9. Skills Gained

- Linux command-line operations
- Nginx installation and configuration
- Basic web server administration
- HTML webpage creation
- Virtual machine management
- NAT networking and port forwarding
- Web server testing and verification
- Basic security awareness

## 10. Future Enhancements

- Configure HTTPS using SSL/TLS.
- Explore Nginx virtual hosts.
- Configure a custom domain name.
- Deploy a more advanced website.
- Explore automated deployment techniques.
- Implement additional server security measures.

## 11. Conclusion

Successfully deployed a custom HTML webpage using Nginx on an Ubuntu Linux virtual machine. Configured VirtualBox NAT port forwarding to access the hosted webpage from the Windows host machine.

This project provided practical experience in Linux administration, Nginx web server deployment, virtualization, and networking.