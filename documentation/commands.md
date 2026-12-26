# Linux Commands Used in the Project

This document contains the Linux commands used during the deployment of the Nginx web server on Ubuntu Linux.

## 1. Network Information

### Command
    ip addr

**Purpose:** Displays network interfaces and their assigned IP addresses.

## 2. Package Management

### Command
    sudo apt update

**Purpose:** Updates the local package index to retrieve the latest package information.

### Command
    sudo apt install nginx -y

**Purpose:** Installs the Nginx web server.

### Command
    sudo apt install curl -y

**Purpose:** Installs curl, a command-line tool used to send HTTP requests and test the web server.

## 3. Nginx Service Management

### Command
    sudo systemctl status nginx

**Purpose:** Checks the status of the Nginx service and verifies whether it is running.

### Command
    sudo systemctl reload nginx

**Purpose:** Reloads the Nginx configuration without completely stopping the service.

## 4. File and Directory Management

### Command
    cd /var/www/html

**Purpose:** Navigates to the default Nginx document root directory.

### Command
    ls -l

**Purpose:** Lists files and directories with detailed information.

### Command
    sudo nano index.html

**Purpose:** Creates or edits the custom HTML webpage using the Nano text editor with administrator privileges.

### Command
    ls -l /var/www/html/

**Purpose:** Displays the files available in the Nginx document root directory.

## 5. Nginx Configuration Inspection

### Command
    cat /etc/nginx/sites-enabled/default

**Purpose:** Displays the default Nginx site configuration.

### Command
    grep -n "index" /etc/nginx/sites-enabled/default

**Purpose:** Searches for the index directive and displays its line number in the Nginx configuration file.

## 6. Configuration Testing

### Command
    sudo nginx -t

**Purpose:** Checks the Nginx configuration for syntax errors before applying changes.

## 7. Web Server Testing

### Command
    curl http://localhost

**Purpose:** Sends an HTTP request to the local Nginx server and displays the HTML response.

## 8. Conclusion

These commands were used to install, configure, manage, and test the Nginx web server on an Ubuntu Linux virtual machine.