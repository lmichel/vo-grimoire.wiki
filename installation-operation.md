# Installation

## Install Elastic Search

This procedure is based on the serendib2023 setup parameters 

## Install Elastic Search

```shell
sudo apt-get install apt-transport-https
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-9.0.3-amd64.deb 
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-9.0.3-amd64.deb.sha512 
shasum -a 512 -c elasticsearch-9.0.3-amd64.deb.sha512 
sudo dpkg -i elasticsearch-9.0.3-amd64.deb 
```

The configuraton is located in `/etc/elasticsearch`

Make sure the secure pack is disable

```shell
sudo grep false /etc/elasticsearch/elasticsearch.yml 
#action.destructive_requires_name: false
xpack.security.enabled: false
sudo service elasticsearch restart 
```

ES is launched at installation time. It must be tested first:
```shell
curl http://localhost:9200 
{
  "name" : "serendib2023.astro.unistra.fr",
  "cluster_name" : "elasticsearch",
  "cluster_uuid" : "xIYaRv68RYiDVjubnh-cLA",
  "version" : {
    "number" : "9.0.3",
    "build_flavor" : "default",
    "build_type" : "deb",
    "build_hash" : "cc7302afc8499e83262ba2ceaa96451681f0609d",
    "build_date" : "2025-06-18T22:09:56.772581489Z",
    "build_snapshot" : false,
    "lucene_version" : "10.1.0",
    "minimum_wire_compatibility_version" : "8.18.0",
    "minimum_index_compatibility_version" : "8.0.0"
  },
  "tagline" : "You Know, for Search"
}
```

## Web Tuning

Edit `/etc/apache2/sites-available/mail_indexation.conf`:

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