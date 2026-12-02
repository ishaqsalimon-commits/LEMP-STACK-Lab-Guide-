# LEMP STACK (Lab Guide)

## Introduction

The LEMP software stack is a group of software components used to serve dynamic web pages and web applications written in PHP.

LEMP is an acronym representing:

- **L** – Linux operating system
- **E** – Nginx (pronounced "Engine-X") web server
- **M** – MySQL database management system
- **P** – PHP programming language

The Linux operating system provides the foundation, Nginx handles web requests, MySQL stores application data, and PHP processes dynamic content.

This guide demonstrates how to install and configure a LEMP stack on an **Ubuntu 20.04 server**.

## Prerequisites

Before starting this tutorial, you will need:

- An Ubuntu 20.04 server.
- A regular, non-root user account.
- Sudo privileges.
- Access to a terminal or SSH connection.
- An internet connection.

---

## Step 1 – Installing the Nginx Web Server

Nginx is a high-performance web server used to display web pages to visitors.

First, update the server's package index:

```bash
sudo apt update
```

Install Nginx:

```bash
sudo apt install nginx
```

When prompted, enter `Y` to confirm the installation.

### Configure the Firewall

If UFW (Uncomplicated Firewall) is enabled, allow Nginx connections.

Check the available application profiles:

```bash
sudo ufw app list
```

**Expected output:**

```text
Available applications:
  Nginx Full
  Nginx HTTP
  Nginx HTTPS
  OpenSSH
```

Allow regular HTTP traffic on port 80:

```bash
sudo ufw allow 'Nginx HTTP'
```

Verify the firewall configuration:

```bash
sudo ufw status
```

**Expected output:**

![Screenshot-1](Screenshot-1.png)

### Test the Nginx Web Server

Find your server's IP address:

```bash
ip addr show eth0 | grep inet | awk '{ print $2; }' | sed 's/\/.*$//'
```

Alternatively, obtain your public IP address:

```bash
curl -4 icanhazip.com
```

Open your browser and enter:

```text
http://server_domain_or_IP
```

You should see the default Nginx landing page.

**Result:** Nginx has been successfully installed and HTTP traffic is enabled.

![Screenshot-2](Screenshot-2.png)

## Step 2 – Installing MySQL

MySQL is a relational database management system used to store and manage application data.

Install MySQL:

```bash
sudo apt install mysql-server
```

Enter `Y` when prompted.

### Secure the MySQL Installation

Run the MySQL security script:

```bash
sudo mysql_secure_installation
```

The script will ask whether you want to enable the VALIDATE PASSWORD PLUGIN.

You can choose:

- `0` – LOW: Minimum length of 8 characters.
- `1` – MEDIUM: Minimum length of 8 characters, numbers, mixed case and special characters.
- `2` – STRONG: Includes dictionary-file checks.

For this lab, you may select:

```text
1
```

Follow the prompts to configure your MySQL installation.

If prompted to confirm your password strength, enter:

```text
Y
```

For the remaining security questions, enter `Y` where appropriate.

### Test the MySQL Installation

Log in to the MySQL console:

```bash
sudo mysql
```

**Expected output:**

![Screenshot-3](Screenshot-3.png)

## Step 3 – Installing PHP

PHP processes dynamic content and allows web applications to communicate with databases.

Since Nginx does not process PHP directly, we need to install PHP-FPM (FastCGI Process Manager).

We also need the PHP MySQL module to allow PHP to communicate with MySQL.

Install the required packages:

```bash
sudo apt install php-fpm php-mysql
```

Enter `Y` to confirm the installation.

**Result:** PHP-FPM and the PHP MySQL extension have been installed successfully.


## Step 4 – Configuring Nginx to Use PHP

In this step, we will configure Nginx to process PHP files using PHP-FPM.

For this lab, we will use `your_domain` as an example domain name.

### 4.1 Create the Website Directory

Create the document root:

```bash
sudo mkdir /var/www/your_domain
```

Assign ownership to your current user:

```bash
sudo chown -R $USER:$USER /var/www/your_domain
```

### 4.2 Create an Nginx Server Block

Create a new configuration file:

```bash
sudo nano /etc/nginx/sites-available/your_domain
```

Add the following configuration:

```nginx
server {
    listen 80;
    server_name your_domain www.your_domain;

    root /var/www/your_domain;

    index index.html index.htm index.php;

    location / {
        try_files $uri $uri/ =404;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/var/run/php/php7.4-fpm.sock;
    }

    location ~ /\.ht {
        deny all;
    }
}
```

**Important:** Ubuntu 20.04 commonly uses PHP 7.4. Confirm your actual PHP-FPM socket before using this configuration:

```bash
ls /var/run/php/
```

If your socket has a different version, update the `fastcgi_pass` directive accordingly.

### 4.3 Understanding the Configuration

| Directive | Description |
|---|---|
| `listen` | Specifies the port Nginx listens on. |
| `server_name` | Specifies the domain name or IP address. |
| `root` | Defines the website's document root. |
| `index` | Specifies the default index files. |
| `location /` | Handles normal website requests. |
| `try_files` | Checks whether requested files or directories exist. |
| `location ~ \.php$` | Handles PHP requests. |
| `fastcgi_pass` | Passes PHP requests to PHP-FPM. |
| `location ~ /\.ht` | Prevents access to `.htaccess` files. |

Save and exit the file:

```text
CTRL + X
Y
ENTER
```

### 4.4 Enable the Nginx Configuration

Create a symbolic link:

```bash
sudo ln -s /etc/nginx/sites-available/your_domain /etc/nginx/sites-enabled/
```

Disable the default configuration:

```bash
sudo unlink /etc/nginx/sites-enabled/default
```

**Note:** To restore the default configuration later, run:

```bash
sudo ln -s /etc/nginx/sites-available/default /etc/nginx/sites-enabled/
```

### 4.5 Test and Reload Nginx

Check the configuration for syntax errors:

```bash
sudo nginx -t
```

If the configuration is successful, you should see:

```text
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

Reload Nginx:

```bash
sudo systemctl reload nginx
```

### 4.6 Create a Test HTML Page

Create an HTML file in your website directory:

```bash
nano /var/www/your_domain/index.html
```

Add the following HTML:

```html
<html>
  <head>
    <title>your_domain website</title>
  </head>

  <body>
    <h1>Hello World!</h1>

    <p>This is the landing page of
    <strong>your_domain</strong>.</p>
  </body>
</html>
```

Save and exit.

Open your browser and visit:

```text
http://server_domain_or_IP
```

You should see the **Hello World!** page.

**Result:** Your Nginx server block is working correctly.

![Screenshot-4](Screenshot-4.png)

## Step 5 – Testing PHP with Nginx

Now we need to test whether Nginx can process PHP files using PHP-FPM.

### 5.1 Create a PHP Information File

Create a file named `info.php`:

```bash
nano /var/www/your_domain/info.php
```

Add the following PHP code:

```php
<?php
phpinfo();
?>
```

Save and exit.

### 5.2 Test PHP in the Browser

Open your browser and visit:

```text
http://server_domain_or_IP/info.php
```

You should see a PHP information page containing details about your PHP installation and server environment.

**Result:** If the PHP information page appears, Nginx is successfully communicating with PHP-FPM.

### 5.3 Remove the PHP Information File

For security reasons, remove the test file after confirming that PHP works.

```bash
sudo rm /var/www/your_domain/info.php
```

**Important:** The `phpinfo()` page exposes sensitive information about your server. Never leave it publicly accessible.

---

## Step 6 – Testing Database Connection from PHP (Optional)

In this final step, we will test whether PHP can connect to MySQL and retrieve information from a database.

### 6.1 Log in to MySQL

```bash
sudo mysql
```

### 6.2 Create a Database

Create a database named `example_database`:

```sql
CREATE DATABASE example_database;
```

### 6.3 Create a Database User

Create a new user named `example_user`:

```sql
CREATE USER 'example_user'@'localhost'
IDENTIFIED BY 'ReplaceWithAStrongPassword!';
```

For a local PHP application, using `localhost` restricts this account to local connections.

### 6.4 Grant Database Privileges

Give the new user permission to access the database:

```sql
GRANT ALL PRIVILEGES ON example_database.*
TO 'example_user'@'localhost';
```

Apply the changes:

```sql
FLUSH PRIVILEGES;
```

Exit MySQL:

```sql
exit
```

**Note:** The original lab uses `mysql_native_password`. MySQL 8 supports different authentication methods, and the correct method depends on your MySQL version and PHP driver. Use the default authentication method unless compatibility requires otherwise.

### 6.5 Test the Database User

Log in using the new account:

```bash
mysql -u example_user -p
```

Enter the password when prompted.

Check that the database is accessible:

```sql
SHOW DATABASES;
```

You should see:

```text
+--------------------+
| Database           |
+--------------------+
| example_database   |
| information_schema |
+--------------------+
```

### 6.6 Create a Test Table

Create a table named `todo_list`:

```sql
CREATE TABLE example_database.todo_list (
    item_id INT AUTO_INCREMENT,
    content VARCHAR(255),
    PRIMARY KEY(item_id)
);
```

### 6.7 Insert Sample Data

Insert some records:

```sql
INSERT INTO example_database.todo_list (content)
VALUES ("My first important item");

INSERT INTO example_database.todo_list (content)
VALUES ("My second important item");

INSERT INTO example_database.todo_list (content)
VALUES ("My third important item");

INSERT INTO example_database.todo_list (content)
VALUES ("And this is one more thing");
```

### 6.8 Retrieve the Database Records

Run the following SQL command:

```sql
SELECT * FROM example_database.todo_list;
```

**Expected output:**

```text
+---------+--------------------------+
| item_id | content                  |
+---------+--------------------------+
|       1 | My first important item  |
|       2 | My second important item |
|       3 | My third important item  |
|       4 | And this is one more thing|
+---------+--------------------------+
```

Exit MySQL:

```sql
exit
```

### 6.9 Create a PHP Database Connection Script

Create a new PHP file:

```bash
nano /var/www/your_domain/todo.php
```

Add the following code:

```php
<?php

$databaseHost = 'localhost';
$databaseName = 'example_database';
$databaseUser = 'example_user';
$databasePassword = 'ReplaceWithAStrongPassword!';

try {

    $db = new PDO(
        "mysql:host=$databaseHost;dbname=$databaseName",
        $databaseUser,
        $databasePassword
    );

    $db->setAttribute(
        PDO::ATTR_ERRMODE,
        PDO::ERRMODE_EXCEPTION
    );

    $query = "SELECT * FROM todo_list";
    $stmt = $db->query($query);

    echo "<h1>Todo List</h1>";

    echo "<ul>";

    while ($row = $stmt->fetch(PDO::FETCH_ASSOC)) {
        echo "<li>" .
        htmlspecialchars($row['content'], ENT_QUOTES, 'UTF-8') .
        "</li>";
    }

    echo "</ul>";

} catch (PDOException $e) {

    error_log($e->getMessage());
    echo "Database connection failed.";

}

?>
```

**Important:** Replace the database name, username and password with your actual database credentials.

The PHP script:

1. Creates a PDO connection to MySQL.
2. Connects to `example_database`.
3. Executes a SELECT query.
4. Retrieves records from the `todo_list` table.
5. Displays the records as an HTML list.

### 6.10 Test the PHP Database Connection

Open your browser and visit:

```text
http://server_domain_or_IP/todo.php
```
![Screenshot-5](Screenshot-5.png)