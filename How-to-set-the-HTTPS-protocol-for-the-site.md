# How to set the HTTPS protocol for the site
## Activate the SSL Module
Enable the module by typing this command in the terminal:
```
sudo a2enmod ssl
```
Now, you have to restart the Apache2 service for the change to be recognized:
```
sudo service apache2 restart
```
## Create a Self-Signed SSL Certificate
Type these commands in the terminal:
```
sudo mkdir /etc/apache2/ssl
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/apache2/ssl/apache.key -out /etc/apache2/ssl/apache.crt
```
You will be asked a number of questions.<br>
Your answers should match those:
```
Country Name (2 letter code) [AU]: IT
State or Province Name (full name) [Some-State]:Bari
Locality Name (eg, city) []:Bari
Organization Name (eg, company) [Internet Widgits Pty Ltd]:Lanit-Tercom
Organizational Unit Name (eg, section) []:Suit
Common Name (e.g. server FQDN or YOUR name) []:suit@mail.it
Email Address []:suit@mail.it
```
## Configure Apache to Use SSL
Type this command:
```
sudo nano /etc/apache2/sites-available/default-ssl.conf
```
With the comments removed, the file looks something like this:
```
<IfModule mod_ssl.c>
    <VirtualHost _default_:443>
        ServerAdmin webmaster@localhost
        DocumentRoot /var/www/html
        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined
        SSLEngine on
        SSLCertificateFile /etc/ssl/certs/ssl-cert-snakeoil.pem
        SSLCertificateKeyFile /etc/ssl/private/ssl-cert-snakeoil.key
        <FilesMatch "\.(cgi|shtml|phtml|php)$">
                        SSLOptions +StdEnvVars
        </FilesMatch>
        <Directory /usr/lib/cgi-bin>
                        SSLOptions +StdEnvVars
        </Directory>
        BrowserMatch "MSIE [2-6]" \
                        nokeepalive ssl-unclean-shutdown \
                        downgrade-1.0 force-response-1.0
        BrowserMatch "MSIE [17-9]" ssl-unclean-shutdown
    </VirtualHost>
</IfModule>
```
Now, you have to modify some entries. The arrows show the rows you have to modify.
```
<IfModule mod_ssl.c>
    <VirtualHost _default_:443>
        ServerAdmin webmaster@localhost ---> ServerAdmin suit@mail.it
                                        ---> ServerName suit
                                        ---> ServerAlias www.suit.it
        DocumentRoot /var/www/html      ---> DocumentRoot /home/YOURUSERNAME/suit/www/
        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined
        SSLEngine on
        SSLCertificateFile /etc/ssl/certs/ssl-cert-snakeoil.pem       ---> SSLCertificateFile /etc/apache2/ssl/apache.crt
        SSLCertificateKeyFile /etc/ssl/private/ssl-cert-snakeoil.key  ---> SSLCertificateKeyFile /etc/apache2/ssl/apache.key
        <FilesMatch "\.(cgi|shtml|phtml|php)$">
                        SSLOptions +StdEnvVars
        </FilesMatch>
        <Directory /usr/lib/cgi-bin>
                        SSLOptions +StdEnvVars
        </Directory>
        BrowserMatch "MSIE [2-6]" \
                        nokeepalive ssl-unclean-shutdown \
                        downgrade-1.0 force-response-1.0
        BrowserMatch "MSIE [17-9]" ssl-unclean-shutdown
    </VirtualHost>
</IfModule>
```
Remember to save the changes by typing <b>CTRL+X</b> to exit from nano, <b>y</b> to save and then <b>enter</b>.
## Activate the SSL Virtual Host
Type these commands:
```
sudo a2ensite default-ssl.conf
sudo service apache2 restart
```
## Test your Setup
On your browser, go to <b>https://localhost/suit/new/home.html</b>. You will get a warning that your browser cannot verify the identity of your server because it has not been signed by one of the certificate authorities that it trusts. Since this is expected, you can hit the "Proceed anyway" button or whatever similar option you have in your browser.