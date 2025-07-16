# Installation

## Web Tuning

Edit /etc/apache2/sites-available/mail_indexation.conf:
```apache
   alias /esmail "/data-local/git/MailIndexation/client/ivoa_web/www"
    <Directory "/data-local/git/MailIndexation/client/ivoa_web/www">
        Options Indexes MultiViews
        AllowOverride None
        Require all granted
        Order allow,deny
        Allow from all
        Header set Access-Control-Allow-Origin "*"
    </Directory>
```

Enable this configuration

```shell
% a2ensite mail_indexation
% systemctl reload apache2
```