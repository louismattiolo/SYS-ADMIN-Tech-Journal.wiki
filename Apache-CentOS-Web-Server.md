How to install Apache on CentOS to set up a Web Server

## Installation 

***

1. Run `sudo yum install -y httpd.`

2. Open the ports for http and https traffic. Simply run `firewall-cmd --add-service=http --permanent` and `firewall-cmd --add-service=https --permanent`.

3. Make sure to reload the firewall.`firewall-cmd --reload`.


***
## Config

1. Turn off the default webpage by removing welcome.conf `sudo rm /etc/httpd/conf.d/welcome.conf`

2. Add your own custom page by doing `sudo nano /var/www/html/index.html` and typing a message.

Here is the code I like to use for creating a temporary page.
``` <!doctype html>
<html>
  <head>
    <title>This is the title of the webpage!</title>
  </head>
  <body>
    <p>This is an example paragraph. Anything in the <strong>body</strong> tag will appear on the page, just like this <strong>p</strong> tag and its contents.</p>
  </body>
</html>
```

***

## PHP

To set up PHP were gonna have to install it first. Run `sudo yum install -y php`

Make sure to restart httpd with `sudo systemctl restart httpd`

Write scripts to index.php
